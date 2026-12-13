# Active Directory Home Lab (Part 1): Users, Groups, Delegation & Folder Access

I built an Active Directory home lab on **Windows Server 2022** (`Practice.local`) inside **Oracle VirtualBox** to practice daily IT support tasks: organizing company departments, managing user access through Security Groups, delegating helpdesk permissions, and securing shared folders.

---

## 1. What I Built in Active Directory

* **Domain Controller (`Practice.local`):** Installed Active Directory Domain Services (AD DS) and DNS on Windows Server 2022 to manage domain logins and resources.
* **Department Organizational Units (OUs):** Created a main `Departments` OU with `Finance` and `IT` sub-OUs inside it to keep user accounts and groups organized by team.
* **Users & Security Groups:** Instead of assigning folder permissions to employees one by one, I created department Security Groups and placed users inside them:
  * **Finance OU:** `Sara Ahmed` and `Omar Saddam` → added to `SG-Finance-Access`.
  * **IT OU:** `Ahmed Sadik` → added to `SG-IT-Access`.
* **Helpdesk Delegation (Least Privilege):** Used the **Delegate Control** wizard on the `Departments` OU so `SG-IT-Access` can create/manage user accounts and reset passwords without giving regular IT staff full `Domain Admins` control over the entire server.

---

## 2. Shared Folder Setup & Troubleshooting (`C:\Finance_Data`)

I created a shared folder (`C:\Finance_Data`) so Finance can edit their files while IT manages folder permissions. While testing the settings, I caught and fixed three real-world issues:

1. **Matched Network Sharing with Folder Security**
   * **Problem:** On the **Sharing** tab, `SG-Finance-Access` only had *Read* checked, while the **Security** tab gave them *Modify*. Because Windows enforces whichever rule is stricter, Finance would have been blocked from saving or editing files over the network.
   * **Fix:** Updated the **Sharing** permissions for `SG-Finance-Access` so both **Sharing** and **Security** allow Finance to read, create, and edit files, while `SG-IT-Access` holds **Full Control** to manage permissions.

2. **Removed Default Domain-Wide Read Access**
   * **Problem:** Because `C:\Finance_Data` was created inside `C:\`, it automatically inherited default permissions that gave `PRACTICE\Users` (every employee in the domain) read access to Finance data.
   * **Fix:** Opened **Advanced Security Settings**, disabled inheritance (converting existing rules into explicit permissions), and removed `PRACTICE\Users` so only `SG-Finance-Access`, `SG-IT-Access`, and core system administrators have access.

3. **Fixed "Access Is Denied" Ownership Error**
   * **Problem:** When saving the updated folder permissions, Windows threw an *Access is denied* error (`Failed to enumerate objects in the container`).
   * **Fix:** Changed the folder **Owner** to the `Administrator` account in **Advanced Security Settings**, which allowed me to remove `PRACTICE\Users` and save the locked-down permissions cleanly.

---

## What I Learned

* **Groups over individuals:** Managing access through Security Groups makes onboarding, offboarding, and department transfers fast and clean.
* **Least privilege:** Delegating specific tasks (like password resets) to an IT group keeps the domain safe without handing out `Domain Admins` rights.
* **Verify folder inheritance:** New folders on `C:\` inherit broad user access by default, so disabling inheritance and checking both the **Sharing** and **Security** tabs is essential before sharing sensitive data.
<img width="925" height="524" alt="ad2" src="https://github.com/user-attachments/assets/4a45c2ab-4a7c-41c0-89e7-3f6dd3e02010" />
<img width="924" height="528" alt="ad" src="https://github.com/user-attachments/assets/9c492222-0497-4bdf-aa0a-726ff341f16e" />
<img width="358" height="472" alt="ad7" src="https://github.com/user-attachments/assets/3b5f886a-d9e7-4f6c-b0a0-7e086c9d2278" />
<img width="353" height="479" alt="ad6" src="https://github.com/user-attachments/assets/6f0492a0-dc50-4701-9ce9-ddfaa84e85df" />
<img width="1142" height="755" alt="ad5" src="https://github.com/user-attachments/assets/d36c3027-f9f4-46e1-979d-28c18ca10f10" />
<img width="1137" height="759" alt="ad4" src="https://github.com/user-attachments/assets/76609a20-ca5f-4eda-93b4-4db1b781676d" />
<img width="918" height="523" alt="ad3" src="https://github.com/user-attachments/assets/3676cf1b-3360-4859-b986-d706af2c6499" />
