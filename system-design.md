# B and P Study Centre Online Results Portal

## 1) Purpose, Scope, and Non‑Goals
**Purpose:** Provide a secure, mobile‑friendly portal for students to view end‑of‑term results online while keeping the physical report book as the official academic record.

**Scope:**
- Results viewing only (no student accounts).
- Data entry by authorized staff.
- Administrative publishing/locking workflow.
- Fees‑based access control identical to physical report book rules.

**Non‑Goals:**
- No payment processing.
- No student dashboards or self‑service accounts.
- No replacement of official physical report book.

## 2) Roles and Permissions
### Admin
- Creates/updates teacher accounts.
- Assigns subjects/classes to subject teachers.
- Assigns class teachers.
- Controls term settings (open/close terms).
- Publishes results and locks them post‑publish.
- Full system access.

### Subject Teacher
- Enters marks only for assigned subject(s) and class(es).
- Views only their assigned subjects/classes.
- Cannot publish results.
- Cannot manage students or fees.

### Class Teacher
- Manages student list for assigned class (add/edit students).
- Views full class results.
- Sees fees status for class students.
- Can allow/withhold result access per student based on fees status.
- Cannot edit marks for subjects they do not teach.
- Cannot publish results globally.

## 3) Student Access (No Accounts)
**Lookup inputs:**
- Registration Number.
- Secondary identifier (surname *or* date of birth).

**Access rules:**
- If results are **not published** → deny access.
- If **fees unpaid** → deny access with clear message.
- If **fees paid** *and* results are published → show results.

## 4) Fees Rule (Same as Physical Report Book)
- Outstanding fees block online access.
- Admin (or bursar) updates fees status.
- Class teachers enforce access visibility based on status.

## 5) Results Handling and Publishing
**Results stored per:** Student, Subject, Class, Term.

**Publishing flow:**
1. Subject teachers complete marks entry for their assigned subjects/classes.
2. Admin reviews completion status.
3. Admin publishes results per term/class.
4. Admin may lock results to prevent edits after publishing.

**Locking rule:**
- When locked, no further edits are allowed without admin unlock.

## 6) Required Disclaimer (Every Results Page)
> “This is an unofficial digital copy. The physical report book remains the official academic record.”

## 7) System Structure (Simple, Maintainable)
### 7.1 Data Entities (Core)
- **User**: id, name, role, status
- **Class**: id, name, level
- **Subject**: id, name
- **Student**: id, reg_no, surname, dob, class_id, status
- **Term**: id, name, academic_year, is_active
- **Result**: student_id, subject_id, class_id, term_id, score, grade
- **Fees Status**: student_id, term_id, paid (bool), updated_by, updated_at
- **Publish State**: term_id, class_id, published (bool), locked (bool), published_at

### 7.2 Key Relationships
- Admin assigns subjects/classes to subject teachers.
- Admin assigns class teacher per class.
- Subject teachers enter results only for assigned subject/class.
- Class teachers manage student list and enforce fees‑based visibility.

### 7.3 Minimal Pages and Flows
**Admin Panel**
- Manage users, classes, subjects, terms.
- Assign subject teachers and class teachers.
- Publish and lock results.

**Teacher Panel**
- Subject Teacher: result entry for assigned subject/class.
- Class Teacher: manage students, view class results, see fees status.

**Student Result Lookup**
- Input: reg_no + surname/DOB.
- Output: results (if allowed) + disclaimer.

## 8) Logic Flow (Core Scenarios)
### A) Result Entry (Subject Teacher)
1. Login.
2. Choose assigned class + subject.
3. Enter marks per student.
4. Save.

### B) Publishing (Admin)
1. Select term/class.
2. Review completeness.
3. Publish.
4. Optionally lock results.

### C) Student Result Access (No Account)
1. Student enters reg_no + surname/DOB.
2. System verifies student identity.
3. Check publish state for class/term.
   - If not published → deny access.
4. Check fees status.
   - If unpaid → deny access with message.
5. If published + paid → show results + disclaimer.

## 9) Access Control Summary
| Action | Admin | Subject Teacher | Class Teacher | Student |
|---|---|---|---|---|
| Manage users | ✅ | ❌ | ❌ | ❌ |
| Assign subjects/classes | ✅ | ❌ | ❌ | ❌ |
| Assign class teachers | ✅ | ❌ | ❌ | ❌ |
| Enter results | ❌ | ✅ (assigned only) | ❌ | ❌ |
| Manage student list | ❌ | ❌ | ✅ (assigned class) | ❌ |
| View full class results | ✅ | ❌ | ✅ | ❌ |
| Publish results | ✅ | ❌ | ❌ | ❌ |
| Lock results | ✅ | ❌ | ❌ | ❌ |
| View own result | ❌ | ❌ | ❌ | ✅ |

## 10) Security and Operational Notes
- Secondary identifier reduces guessable access.
- Separation of duties matches current school workflow.
- No student accounts or dashboards.
- Mobile‑friendly, simple UI for student lookup.
- Audit trail on key actions (publish, lock, fees updates).

## 11) Implementation Checklist
- [ ] Role‑based access control enforced server‑side.
- [ ] Fees status check before showing results.
- [ ] Publish state check before showing results.
- [ ] Mandatory disclaimer rendered on result page.
- [ ] Lock state enforced for all edits post‑publish.
