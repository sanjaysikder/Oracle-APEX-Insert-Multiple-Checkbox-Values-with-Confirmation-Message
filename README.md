# Oracle APEX – Insert Multiple Checkbox Values with Confirmation Message
## 📌 Objective

- This guide explains how to:

- Create a Checkbox Group item
- Populate it dynamically using LOV (List of Values)
- Insert multiple selected values into a table
- Show a confirmation (success) message
## 🧩 Step 1: Create Checkbox Group Item
- Item Name: P108_MENU
- Type: Checkbox Group
## 🧾 Step 2: Define List of Values (LOV)

``` Go to List of Values → SQL Query and use:

SELECT  M_LABEL||'(Page-'||d.M_TARGET||')' d, M_TARGET r
FROM    DYNAMIC_MENU D
WHERE   M_TARGET IS NOT NULL

MINUS

SELECT DISTINCT M_LABEL||'(Page-'||d.M_TARGET||')' d, M_TARGET r
FROM    DYNAMIC_MENU D, USER_ACCESS A
WHERE   D.M_TARGET = A.PAGE_ID
AND     p_userid = :P108_USER_ID
AND     d.M_TARGET IS NOT NULL
ORDER BY r ASC;

```
🔎 Explanation
Displays menu items not yet assigned to the selected user
Uses MINUS to exclude already assigned records
## 🧠 Step 3: PL/SQL Process for Insert

` Create a Process or Dynamic Action → Execute PL/SQL Code

```Dynamic Action plsql code
DECLARE
    l_ids apex_t_varchar2;
    v_id  NUMBER;
BEGIN
    -- Split checkbox values (colon-separated)
    l_ids := apex_string.split(:P108_MENU, ':');

    FOR i IN 1 .. l_ids.COUNT LOOP

        -- Generate new ACCESS_ID
        SELECT NVL(MAX(ACCESS_ID),0) + 1
        INTO v_id
        FROM USER_ACCESS;

        -- Insert record
        INSERT INTO USER_ACCESS 
        (ACCESS_ID, PAGE_ID, P_USERID, INSERT_DATE, INSERT_BY, STATUS)
        VALUES 
        (v_id, l_ids(i), :P108_USER_ID, SYSDATE, :APP_USER, 1);

    END LOOP;

    -- Success message
    apex_application.g_print_success_message := 'Access granted successfully.';

END;

```
## ⚡ Step 4: Create Dynamic Action
1. Create Button
- Name: SAVE_ACCESS
2. Dynamic Action Settings
- Property	Value
- Event	Click
- Selection Type	Button
- Button	SAVE_ACCESS
3. True Action → Execute PL/SQL Code
- Paste the PL/SQL block from Step 3
- Items to Submit:
P108_MENU, P108_USER_ID
4. Optional: Add Refresh Action
- Refresh report/region after insert (if needed)

## ✅ Step 5: Show Confirmation Message
- Option 1: Built-in Success Message (Recommended)

``` Already included in PL/SQL:

apex_application.g_print_success_message := 'Access granted successfully.';

```

 # Thank you
 ## Sanjay Sikder

 You can connect with me on [LinkedIn](https://www.linkedin.com/in/sanjay-sikder/)!
