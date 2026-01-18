# iMro Specification Files

**Last Updated:** 2026-01-17T22:50:00Z

---

## Active Specification

### **MASTER-SPEC.md** (THE ONLY FILE YOU NEED)
**Size:** 5,625 lines (220 KB)
**Status:** Production-ready, comprehensive specification

**Contains:**
1. **Tech Stack** - All 60+ technologies with rationale
2. **Screen Inventory** - Every UI element documented
3. **Component Architecture** - Complete 5-layer dependency tree
4. **Database Schemas** - MySQL ready-to-execute SQL
5. **API Specifications** - 7 REST endpoints with examples
6. **LLM Prompts** - Copy-paste ready prompts for Claude
7. **State Management** - Zustand store structure
8. **Error Handling** - Retry logic and fallback strategies
9. **UI Components** - shadcn/ui components (Next.js + Tailwind)
10. **Sprint Plan** - 5 sprints with deliverables
11. **Testing Strategy** - Bottom-up testing approach

**Quick Navigation:**
```bash
# Jump to specific sections
grep "# PART 1: TECH STACK" MASTER-SPEC.md -n
grep "# PART 2: SCREEN INVENTORY" MASTER-SPEC.md -n
grep "# PART 3: COMPONENT ARCHITECTURE" MASTER-SPEC.md -n
grep "# PART 4-9: TECHNICAL IMPLEMENTATION" MASTER-SPEC.md -n
grep "# PART 10-11: SPRINT PLAN" MASTER-SPEC.md -n
```

---

## Quick Start Guide

### 1. Read the Spec
```bash
# Open master spec
open MASTER-SPEC.md
```

### 2. Set Up Database
```bash
# Extract and run MySQL schema
grep -A 200 "CREATE TABLE users" MASTER-SPEC.md > schema.sql
mysql -u root -p imro_dev < schema.sql
```

### 3. Initialize Project
```bash
# Create Next.js project
pnpm create next-app imro --typescript --tailwind --app --use-pnpm

# Install shadcn/ui
cd imro
npx shadcn@latest init
npx shadcn@latest add button card input badge dialog sheet tabs scroll-area
```

### 4. Start Development
```bash
# Sprint 1: Build 35 primitives (see MASTER-SPEC.md section 10)
# Sprint 2: Build 40 components
# Sprint 3: Build 25 features
# Sprint 4: Build 10 modules
# Sprint 5: Application + infrastructure
```

---

## Spec History

**v1.0** (2026-01-17 18:00) - Initial spec split across 5 files
**v2.0** (2026-01-17 22:50) - Consolidated into MASTER-SPEC.md ✅

---

## Questions?

**Tech Stack:** See MASTER-SPEC.md Part 1
**Database Schema:** See MASTER-SPEC.md Part 4
**API Endpoints:** See MASTER-SPEC.md Part 5
**UI Components:** See MASTER-SPEC.md Part 9
**Sprint Plan:** See MASTER-SPEC.md Part 10

**Everything is in MASTER-SPEC.md**
