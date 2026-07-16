# README

## Overview

This submission fixes three bugs in the Python backend and two issues in the React frontend. The goal was to improve security, correctness, and React best practices while keeping the original functionality unchanged.

---

## Python Bugs

### Bug 1 – SQL Injection

- **Issue:** The SQL query was built using string interpolation, allowing user input to be injected directly into the query.
- **Fix:** Replaced the dynamic query with a parameterized query using `?` placeholders.
- **Benefit:** Prevents SQL injection attacks and safely handles user input.

### Bug 2 – Off-by-One Error

- **Issue:** The loop used `range(len(line_items) - 1)`, causing the last invoice line item to be skipped when calculating the subtotal.
- **Fix:** Iterated over all items using a `for item in line_items` loop.
- **Benefit:** Ensures every line item is included in the total.

### Bug 3 – Incorrect Financial Rounding

- **Issue:** `round(total)` rounded the final amount to the nearest whole number, causing the loss of decimal precision required for financial values.
- **Fix:** Changed it to `round(total, 2)` so the total is rounded to two decimal places.
- **Benefit:** Preserves cents in the final amount, making the calculation appropriate for financial data.

## React Issues

### Issue 1 – Search Filter Lag

- **Issue:** The filter logic used the `searchTerm` state immediately after calling `setSearchTerm()`. Since React state updates are asynchronous, the filter always used the previous value, causing a one-character delay.
- **Fix:** Stored the latest input in a local variable (`const value = e.target.value`) and used it for filtering.
- **Benefit:** The search results update immediately with every keystroke.

### Issue 2 – Missing `key` Prop

- **Issue:** List items rendered using `.map()` did not include a unique `key` prop.
- **Fix:** Added `key={inv.id}` to each `<li>` element.
- **Benefit:** Allows React to efficiently identify list items during re-rendering and removes the React warning.

---

## Assumptions Made

- Every invoice has a unique `id` that can be used as the React `key`.
- Invoice line items contain a valid numeric `amount` field.
- Financial calculations should preserve two decimal places.
- OCR and table extraction for scanned PDFs are performed before documents enter the RAG pipeline.
- Invoice metadata (vendor name, invoice date, document type, etc.) is available for filtering during retrieval.

---

## What I Would Do With More Time

- Refactor the React component to remove the filtered state entirely and derive it directly from `searchTerm` to avoid duplicated state.
- Implement database connection pooling and thread-safe session management to ensure the backend can safely handle concurrent requests without data corruption or race conditions.
- Add input validation and robust exception handling for database operations.
- Write comprehensive unit tests for the Python processing functions and the React UI component.
- Add pagination and a debounced search handler to improve frontend performance when dealing with massive invoice datasets.
- Improve the RAG pipeline by combining vector search with metadata filtering, document reranking, and deterministic calculations for financial queries to maximize answer accuracy.