# Configurable Dashboard Implementation Guide

## Overview

A **configurable dashboard** for ePFile allows users to personalize their viewing experience by selecting, arranging, and customizing widgets displaying key metrics, analytics, and document management data.

---

## Architecture Design

### System Components

```
┌─────────────────────────────────────────────────────────────┐
│                    USER DASHBOARD                           │
│  (Next.js Page with Drag-Drop Grid Layout)                  │
└────────────────────┬────────────────────────────────────────┘
                     │
    ┌────────────────┴─────────────────┐
    │                                   │
┌───▼──────────────────┐   ┌───────────▼─────────┐
│  Widget Manager      │   │ Configuration Store │
│  (Add/Remove/Arrange)│   │ (Zustand + Redis)   │
└───┬──────────────────┘   └───────────┬─────────┘
    │                                   │
    └────────┬────────────────┬─────────┘
             │                │
    ┌────────▼─────────┐  ┌───▼───────────────┐
    │  Dashboard API   │  │  User Preferences │
    │  (NestJS)        │  │  (PostgreSQL)     │
    └────────┬─────────┘  └────────┬──────────┘
             │                     │
    ┌────────┴─────────────────────┴──────────┐
    │    Data Aggregation Layer                │
    ├───────────────────────────────────────────┤
    │ • File Statistics  • User Activity        │
    │ • Compliance Metrics  • Document Trends   │
    │ • Audit Logs  • Workflow Status           │
    └───────────────────────────────────────────┘
             │
    ┌────────▼─────────────────────────┐
    │  PostgreSQL / Redis Cache         │
    │  (Aggregated Metrics)             │
    └──────────────────────────────────┘
```

---

## Widget System Design

### Widget Types

| Widget Type | Data Source | Refresh Rate | Use Case |
|------------|------------|-------------|----------|
| **Key Metrics Card** | PostgreSQL aggregates | 5 min | Total files, pending approvals |
| **Time Series Chart** | PostgreSQL + historical | 15 min | Document uploads trend |
| **Donut/Bar Chart** | PostgreSQL queries | 10 min | File types, departments |
| **Activity Feed** | Audit logs + Redis | Real-time | Recent document actions |
| **Workflow Status** | WorkflowService | 2 min | Pending approvals, bottlenecks |
| **Compliance Alert** | Compliance engine | Real-time | Expiring certifications, due dates |
| **Search Results** | Elasticsearch | On-demand | Document search shortcuts |
| **User Activity** | Audit Service | Real-time | Who viewed/edited documents |

### Widget Configuration Schema

```typescript
interface Widget {
  id: string;                    // Unique widget instance ID
  type: WidgetType;              // Type of widget
  title: string;                 // Display title
  position: {
    x: number;                   // Grid position
    y: number;
    width: number;               // Grid units (1-4)
    height: number;              // Grid units (1-3)
  };
  settings: {
    metric?: string;             // For metrics cards (e.g., 'total_files')
    timeRange?: 'day' | 'week' | 'month' | 'year';
    filters?: FilterObject;       // Department, file type, status
    color?: string;              // Theme color
    refreshInterval?: number;    // seconds
  };
  isVisible: boolean;
  isLocked: boolean;             // Prevent accidental changes
  createdAt: Date;
  updatedAt: Date;
}

interface DashboardConfig {
  id: string;                    // Dashboard ID
  userId: string;                // Owner
  name: string;                  // "My Dashboard", "HR Overview"
  isDefault: boolean;
  widgets: Widget[];
  layout: 'grid' | 'rows';      // Layout style
  gridCols: number;              // 4, 6, 12 columns
  theme: 'light' | 'dark';
  refreshAllInterval: number;    // Global refresh in seconds
  createdAt: Date;
  updatedAt: Date;
}
```

---

## Database Schema

### Tables Required

```sql
-- Store user dashboard configurations
CREATE TABLE dashboard_configs (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  name VARCHAR(255) NOT NULL,
  is_default BOOLEAN DEFAULT FALSE,
  layout VARCHAR(50) DEFAULT 'grid',
  grid_cols INTEGER DEFAULT 12,
  theme VARCHAR(20) DEFAULT 'light',
  refresh_all_interval INTEGER DEFAULT 300,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  UNIQUE(user_id, name)
);

-- Store individual widget configurations
CREATE TABLE dashboard_widgets (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  dashboard_config_id UUID NOT NULL REFERENCES dashboard_configs(id) ON DELETE CASCADE,
  widget_type VARCHAR(100) NOT NULL,
  title VARCHAR(255) NOT NULL,
  position_x INTEGER NOT NULL,
  position_y INTEGER NOT NULL,
  width INTEGER DEFAULT 3,
  height INTEGER DEFAULT 2,
  settings JSONB DEFAULT '{}',
  is_visible BOOLEAN DEFAULT TRUE,
  is_locked BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  INDEX idx_dashboard_config (dashboard_config_id)
);

-- Cache aggregated metrics
CREATE TABLE dashboard_metrics_cache (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  metric_key VARCHAR(255) NOT NULL UNIQUE,
  metric_value JSONB NOT NULL,
  user_id UUID REFERENCES users(id) ON DELETE SET NULL,
  expires_at TIMESTAMP NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  INDEX idx_metric_key (metric_key),
  INDEX idx_expires_at (expires_at)
);

-- User widget preferences (favorited, custom settings)
CREATE TABLE user_widget_preferences (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  widget_type VARCHAR(100) NOT NULL,
  preferences JSONB DEFAULT '{}',
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  UNIQUE(user_id, widget_type)
);
```

---

## Backend Implementation (NestJS)

### Dashboard Service Structure

```typescript
// dashboard.service.ts
@Injectable()
export class DashboardService {
  
  // CRUD Operations
  async createDashboard(userId: string, config: CreateDashboardDto): Promise<DashboardConfig>
  async updateDashboard(dashboardId: string, updates: UpdateDashboardDto): Promise<DashboardConfig>
  async deleteDashboard(dashboardId: string): Promise<void>
  async getDashboardById(dashboardId: string): Promise<DashboardConfig>
  async getUserDashboards(userId: string): Promise<DashboardConfig[]>
  async setDefaultDashboard(userId: string, dashboardId: string): Promise<void>
  
  // Widget Management
  async addWidget(dashboardId: string, widget: CreateWidgetDto): Promise<Widget>
  async updateWidget(widgetId: string, updates: UpdateWidgetDto): Promise<Widget>
  async removeWidget(widgetId: string): Promise<void>
  async reorderWidgets(dashboardId: string, order: WidgetOrder[]): Promise<void>
  
  // Metrics & Data
  async getWidgetData(widgetId: string): Promise<any>
  async aggregateMetrics(filters: FilterObject): Promise<MetricsData>
  async getFileStatistics(): Promise<FileStats>
  async getComplianceMetrics(): Promise<ComplianceStats>
  async getActivityFeed(limit: number): Promise<ActivityLog[]>
}
```

### API Endpoints

```
# Dashboard Management
GET    /api/dashboards              - List user's dashboards
POST   /api/dashboards              - Create new dashboard
GET    /api/dashboards/:id          - Get dashboard config
PUT    /api/dashboards/:id          - Update dashboard
DELETE /api/dashboards/:id          - Delete dashboard
POST   /api/dashboards/:id/default  - Set as default

# Widget Management
POST   /api/dashboards/:id/widgets  - Add widget
PUT    /api/widgets/:id             - Update widget
DELETE /api/widgets/:id             - Remove widget
POST   /api/widgets/reorder         - Reorder widgets

# Data & Metrics
GET    /api/widgets/:id/data        - Get widget data
GET    /api/metrics/file-stats      - File statistics
GET    /api/metrics/compliance      - Compliance metrics
GET    /api/metrics/activity        - Activity feed
GET    /api/metrics/custom          - Custom aggregations
```

---

## Frontend Implementation (Next.js + React)

### Key Components

```typescript
// Directory Structure
frontend/
├── components/
│   ├── Dashboard/
│   │   ├── DashboardContainer.tsx      // Main layout
│   │   ├── DashboardHeader.tsx         // Title, settings
│   │   ├── GridLayout.tsx              // Drag-drop grid
│   │   ├── WidgetLibrary.tsx           // Add widgets modal
│   │   ├── widgets/
│   │   │   ├── MetricsCard.tsx
│   │   │   ├── ChartWidget.tsx
│   │   │   ├── ActivityFeed.tsx
│   │   │   ├── ComplianceAlerts.tsx
│   │   │   └── ... more widgets
│   │   └── settings/
│   │       ├── DashboardSettings.tsx
│   │       ├── WidgetSettings.tsx
│   │       └── ThemeSelector.tsx
│   └── hooks/
│       ├── useDashboard.ts            // Fetch/update dashboard
│       ├── useWidgetData.ts           // Get widget data
│       └── useDashboardStore.ts       // Zustand store
├── pages/
│   ├── dashboard/
│   │   ├── [[...slug]].tsx            // Main dashboard page
│   │   └── settings.tsx               // Dashboard settings
```

### State Management (Zustand)

```typescript
// stores/dashboardStore.ts
export const useDashboardStore = create<DashboardStore>((set, get) => ({
  dashboards: [],
  activeDashboard: null,
  widgets: [],
  isEditing: false,
  
  // Load dashboards
  loadDashboards: async (userId) => { /* ... */ },
  
  // Dashboard operations
  addDashboard: async (config) => { /* ... */ },
  updateDashboard: async (dashboardId, updates) => { /* ... */ },
  deleteDashboard: async (dashboardId) => { /* ... */ },
  setActiveDashboard: (dashboardId) => { /* ... */ },
  
  // Widget operations
  addWidget: async (dashboardId, widget) => { /* ... */ },
  updateWidget: async (widgetId, updates) => { /* ... */ },
  removeWidget: async (widgetId) => { /* ... */ },
  reorderWidgets: async (dashboardId, order) => { /* ... */ },
  
  // UI state
  toggleEditMode: () => set(state => ({ isEditing: !state.isEditing })),
  
  // Data management
  syncWithServer: async () => { /* ... */ },
}));
```

### Grid Layout with Drag-Drop

```typescript
// Use 'react-grid-layout' for production
import GridLayout from 'react-grid-layout';

export const DashboardGrid: React.FC<Props> = ({ widgets, onLayoutChange }) => {
  const layout = widgets.map(w => ({
    i: w.id,
    x: w.position.x,
    y: w.position.y,
    w: w.position.width,
    h: w.position.height,
    static: w.isLocked,
  }));

  return (
    <GridLayout
      className="dashboard-grid"
      layout={layout}
      cols={12}
      rowHeight={60}
      width={1200}
      isDraggable={!isLocked}
      isResizable={!isLocked}
      onLayoutChange={onLayoutChange}
    >
      {widgets.map(widget => (
        <div key={widget.id} className="widget-container">
          <Widget widgetConfig={widget} />
        </div>
      ))}
    </GridLayout>
  );
};
```

---

## Role-Based Dashboard Variations

### HR Manager Dashboard
- **Widgets**: Total employees, pending documents, compliance status, department breakdown
- **Filters**: By department, location, document type
- **Permissions**: View all employees' data

### Employee Dashboard
- **Widgets**: My documents, pending uploads, expiring certifications, approvals
- **Filters**: Personal documents only
- **Permissions**: View only their own data

### Admin Dashboard
- **Widgets**: System health, audit logs, user activity, storage usage, backup status
- **Filters**: By date range, user, action type
- **Permissions**: Full system visibility

### Compliance Officer Dashboard
- **Widgets**: Compliance violations, expiring documents, audit trails, policy adherence
- **Filters**: By policy, department, due date
- **Permissions**: Compliance-focused queries

---

## Real-Time Updates

### WebSocket Implementation

```typescript
// Use Socket.io for real-time updates
@WebSocketGateway()
export class DashboardGateway {
  @SubscribeMessage('subscribe-widget')
  handleSubscribe(client: Socket, widgetId: string) {
    client.join(`widget-${widgetId}`);
  }

  @SubscribeMessage('unsubscribe-widget')
  handleUnsubscribe(client: Socket, widgetId: string) {
    client.leave(`widget-${widgetId}`);
  }

  // Emit updates when data changes
  notifyWidgetUpdate(widgetId: string, data: any) {
    this.server.to(`widget-${widgetId}`).emit('data-updated', data);
  }
}
```

---

## Performance Optimization

### Caching Strategy

```
Widget Data Refresh Strategy:
├── Real-time (Activity Feed, Alerts)
│   └── WebSocket updates
├── 2-minute (Workflow Status, Approvals)
│   └── Redis cache + polling
├── 5-minute (Key Metrics, Statistics)
│   └── Redis cache + background job
└── 15-minute (Trends, Reports)
    └── Database materialized views

Cache Keys:
- widget:{widgetId}:data
- user:{userId}:metrics:{timeRange}
- dashboard:{dashboardId}:config
```

### Database Optimization

```sql
-- Materialized Views for common metrics
CREATE MATERIALIZED VIEW file_statistics AS
SELECT 
  DATE_TRUNC('day', created_at) as date,
  file_type,
  COUNT(*) as count,
  SUM(size) as total_size
FROM files
GROUP BY DATE_TRUNC('day', created_at), file_type;

CREATE INDEX idx_file_stats_date ON file_statistics(date DESC);

-- Background job: Refresh statistics every hour
-- Use pg_cron or Bull job queue
```

---

## Security Considerations

### Access Control

```typescript
// Middleware to verify dashboard ownership
export class DashboardOwnershipGuard implements CanActivate {
  canActivate(context: ExecutionContext): boolean {
    const request = context.switchToHttp().getRequest();
    const dashboardId = request.params.id;
    const userId = request.user.id;
    
    // Verify user owns this dashboard or has admin role
    return verifyOwnership(dashboardId, userId);
  }
}

// Apply to sensitive endpoints
@UseGuards(DashboardOwnershipGuard)
@Put('/dashboards/:id')
updateDashboard() { /* ... */ }
```

### Data Filtering

```typescript
// Ensure users only see data they have access to
async getFileStatistics(userId: string, filters: FilterObject) {
  const allowedDepartments = await getUserAccessibleDepartments(userId);
  
  return db.query(`
    SELECT * FROM file_statistics 
    WHERE department IN ($1)
    AND created_at > NOW() - $2::interval
  `, [allowedDepartments, `${filters.timeRange}`]);
}
```

---

## Example: Dashboard Templates

### HR Overview (Pre-configured)

```json
{
  "name": "HR Overview",
  "widgets": [
    {
      "type": "key-metrics",
      "title": "Total Employees",
      "settings": { "metric": "total_employees" },
      "position": { "x": 0, "y": 0, "width": 3, "height": 2 }
    },
    {
      "type": "key-metrics",
      "title": "Pending Documents",
      "settings": { "metric": "pending_uploads" },
      "position": { "x": 3, "y": 0, "width": 3, "height": 2 }
    },
    {
      "type": "chart",
      "title": "Document Upload Trend",
      "settings": { 
        "chart_type": "line",
        "timeRange": "month"
      },
      "position": { "x": 6, "y": 0, "width": 6, "height": 3 }
    },
    {
      "type": "compliance-alerts",
      "title": "Expiring Certifications",
      "position": { "x": 0, "y": 2, "width": 6, "height": 3 }
    },
    {
      "type": "activity-feed",
      "title": "Recent Activity",
      "position": { "x": 6, "y": 3, "width": 6, "height": 3 }
    }
  ]
}
```

---

## Implementation Roadmap

### Phase 1: MVP (Weeks 1-2)
- [ ] Database schema and migrations
- [ ] Basic CRUD endpoints
- [ ] Simple grid layout without drag-drop
- [ ] 3-4 essential widgets (metrics, activity, alerts)
- [ ] User preference storage

### Phase 2: Enhanced UX (Weeks 3-4)
- [ ] Drag-drop grid layout
- [ ] Widget library modal
- [ ] Dashboard templates
- [ ] Real-time updates (WebSocket)
- [ ] Theme switcher

### Phase 3: Advanced Features (Weeks 5-6)
- [ ] Custom metric creation
- [ ] Dashboard sharing & collaboration
- [ ] Export/PDF generation
- [ ] Widget scheduling
- [ ] Advanced caching strategy

### Phase 4: Analytics & Polish (Weeks 7-8)
- [ ] Usage analytics
- [ ] Performance optimization
- [ ] Mobile responsiveness
- [ ] Accessibility improvements
- [ ] Documentation & training materials

---

## Summary

This configurable dashboard implementation provides:
✅ Flexible widget system for diverse metrics  
✅ Drag-drop interface for user customization  
✅ Role-based dashboard variations  
✅ Real-time data updates  
✅ Scalable architecture with caching  
✅ Enterprise-grade security  
✅ Easy to extend with new widget types  

Perfect for ePFile's diverse user base (HR managers, employees, compliance officers, admins).
