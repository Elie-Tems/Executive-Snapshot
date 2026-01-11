# API Integration Guide - Active Head Insights

## סטטוס: Supabase נותק בהצלחה ✅

הפרויקט עבר מ-Supabase ל-API חיצוני. להלן המידע הנדרש להשלמת האינטגרציה.

---

## 🔧 שינויים שבוצעו

### 1. קבצי תצורה
- ✅ **`.env`** - הוסרו משתני Supabase, נוסף `VITE_API_BASE_URL`
- ✅ **`src/lib/api-client.ts`** - נוצרה שכבת API חדשה
- ✅ **`src/lib/data-service.ts`** - עודכן לשימוש ב-API החדש
- ✅ **`src/hooks/useAuth.ts`** - עודכן למערכת אימות מבוססת API
- ✅ **`src/pages/Index.tsx`** - עודכן להסרת תלות ב-Supabase

### 2. קבצים שדורשים עדכון נוסף
- ⚠️ **`src/components/data-import/ImportConfirmModal.tsx`** - דורש עדכון לאחר קבלת פרטי API

---

## 📋 API Endpoints הנדרשים

### Authentication
```
POST   /auth/login          - התחברות
POST   /auth/register       - הרשמה
GET    /auth/user           - קבלת פרטי משתמש נוכחי
GET    /auth/user/:id/role  - קבלת תפקיד משתמש
```

### Customers
```
GET    /customers                        - רשימת לקוחות (query: ?limit=100)
GET    /customers/count                  - ספירת לקוחות
GET    /customers/:id                    - לקוח לפי ID
GET    /customers/:id/transactions       - לקוח עם עסקאות
GET    /customers/by-phone/:phone        - חיפוש לפי טלפון
GET    /customers/search                 - חיפוש (query: ?q=term&limit=20)
```

### Transactions
```
GET    /transactions                     - רשימת עסקאות
                                          Query params: ?startDate=&endDate=&product=&limit=
GET    /transactions/overrides           - עסקאות עם שינויים ידניים
GET    /transactions/unclassified/count  - ספירת עסקאות לא מסווגות
```

### Mappings
```
GET    /mappings/lead-sources            - מיפוי מקורות לידים
GET    /mappings/sales-reps              - מיפוי נציגי מכירות
GET    /mappings/churn-reasons           - מיפוי סיבות עזיבה
```

### Configuration
```
GET    /price-list                       - מחירון
GET    /classification-rules             - כללי סיווג מוצרים
```

### Sync & Audit
```
GET    /sync-runs                        - היסטוריית סנכרונים (query: ?limit=50&latest=true)
GET    /audit-log                        - לוג ביקורת (query: ?limit=100)
POST   /audit-log                        - הוספת רשומת ביקורת
```

### Profiles
```
GET    /profiles/:userId                 - פרופיל משתמש
```

---

## 🔐 Authentication Flow

הפרויקט משתמש ב-token-based authentication:

1. **Login**: POST `/auth/login` מחזיר `{ user, token }`
2. **Token Storage**: נשמר ב-`localStorage` תחת `auth_token`
3. **API Requests**: כל בקשה צריכה לכלול את ה-token ב-headers

### דוגמה לשימוש
```typescript
// api-client.ts מוסיף אוטומטית את ה-token
const token = localStorage.getItem('auth_token');
headers: {
  'Authorization': `Bearer ${token}`,
  'Content-Type': 'application/json'
}
```

---

## 📊 Data Models

### Customer
```typescript
{
  id: string;
  internal_id: string | null;
  name: string;
  phone_normalized: string;
  lead_source_raw: string | null;
  lead_source_group: string | null;
  lead_source_type: 'Paid' | 'Organic' | 'Referral' | 'Direct' | 'Unknown' | null;
  sales_rep_raw: string | null;
  sales_rep_id: string | null;
  sales_rep_name: string | null;
  sales_team: string | null;
  created_at: string;
}
```

### Transaction
```typescript
{
  id: string;
  customer_id: string;
  purchase_date: string;
  amount_paid: number;
  users_count: number;
  cancel_date: string | null;
  churn_reason_raw: string | null;
  churn_reason_group: string | null;
  product_classified: string | null;
  duration_months: number | null;
  list_price: number | null;
  discount_amount: number | null;
  discount_percent: number | null;
  is_override: boolean;
  override_reason: string | null;
  override_user_id: string | null;
  override_date: string | null;
  created_at: string;
}
```

---

## ⚙️ הגדרת Environment

עדכן את קובץ `.env`:
```env
VITE_API_BASE_URL="https://your-api-domain.com/api"
```

---

## 🚀 צעדים הבאים

1. **ספק את פרטי ה-API** - URL בסיס ו-endpoints
2. **אימות חיבור** - בדוק שה-API עובד
3. **עדכון ImportConfirmModal** - לאחר קבלת endpoint לייבוא נתונים
4. **בדיקות** - ודא שכל הפונקציונליות עובדת

---

## 📝 הערות חשובות

- כל הפונקציות ב-`data-service.ts` מחזירות `Promise` עם טיפול בשגיאות
- מערכת האימות פשוטה ומבוססת על localStorage
- ניתן להוסיף middleware ל-API client לטיפול ב-token refresh
- הפרויקט תומך בחישובי churn inference בצד הלקוח

---

## 🔄 Migration Status

| Component | Status | Notes |
|-----------|--------|-------|
| API Client | ✅ Complete | `src/lib/api-client.ts` |
| Data Service | ✅ Complete | All functions migrated |
| Auth System | ✅ Complete | Token-based auth |
| Dashboard | ✅ Complete | Using new API |
| Data Import | ⚠️ Pending | Waiting for API details |

---

**נוצר בתאריך:** 11 ינואר 2026
**גרסה:** 1.0
