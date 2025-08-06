### User Listing Query
**Purpose:**
   The following query generates a comprehensive user role assignment report for Oracle Fusion ERP applications.
   It provides detailed information about user accounts, their associated roles, and assignment status
   including both current and historical data with proper effective dates support.

```oracle
SELECT pu.user_guid
     , pu.username
     , papf.person_number employee_number
     , ppnf.full_name employee_name
     , pu.active_flag user_active_flag
     , CASE 
         WHEN pu.party_id IS NULL 
           THEN 'INTERNAL'
         ELSE 'EXTERNAL'
       END user_type     
     , pu.start_date user_start_date
     , pu.end_date user_end_date
     , pr.role_guid
     , pr.role_name
     , pur.active_flag assignment_active_flag
     , pur.start_date assignment_start_date
     , pur.end_date assignment_end_date
  FROM per_roles_dn_vl pr
     , per_user_roles pur
     , per_person_names_f ppnf
     , per_all_people_f papf
     , per_users pu
 WHERE pur.role_id = pr.role_id
   AND pu.user_id = pur.user_id
   AND SYSDATE BETWEEN ppnf.effective_start_date (+) 
                   AND ppnf.effective_end_date (+)
   AND ppnf.name_type(+)  =  'GLOBAL'
   AND ppnf.person_id (+) = papf.person_id
   AND SYSDATE BETWEEN papf.effective_start_date (+) 
                   AND papf.effective_end_date (+)
   AND pu.person_id = papf.person_id (+)
 ORDER BY pu.username
        , pr.role_name;
```

### Role Listing Query
**Purpose:** This query generates a comprehensive role catalog report that provides detailed metadata about all available roles in Oracle Fusion ERP along with current assignment statistics. It serves as a master inventory of roles with usage analytics for role governance and optimization.

```oracle
SELECT pr.role_guid
     , pr.role_common_name
     , pr.role_name
     , pr.description
     , pr.abstract_role
     , pr.job_role
     , pr.data_role
     , pr.active_flag
     , (SELECT COUNT(1)
          FROM per_user_roles pur
         WHERE SYSDATE BETWEEN NVL(pur.start_date, SYSDATE) 
                           AND NVL(pur.end_date, SYSDATE + 1)
           AND pur.active_flag = 'Y'
           AND pur.role_id = pr.role_id) assignment_count
  FROM per_roles_dn_vl pr
 ORDER BY pr.role_name;
```

