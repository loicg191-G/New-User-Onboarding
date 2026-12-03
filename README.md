# New User Onboarding - Microsoft 365 & IT Infrastructure
This project demonstrates the complete IT administrative workflow for onboarding a new employee in Microsoft 365, covering user account creation, licensing, group membership configuration, and secure authentication setup.

<h2>Environments and Technologies Used</h2>

- Microsoft 365 admin center
- Microsoft Entra

<h2>Operating Systems Used </h2>

- Windows 11</b> (21H2)


## Account Provisioning & Directory Setup

* **Identity Management:** Create the user account in Microsoft 365 admin center (Azure AD) following the standard naming convention (`john.jones@Bline210.onmicrosoft.com`).
  - Open Microsoft 365 Admin Center
  - Go to Users > Active users
  - Select *Add a user*
  - Enter the employee's name, display name, and username
  - Set an initial password and require password change at first sign-in
<img width="923" height="548" alt="Screenshot 2026-12-02 085128" src="https://github.com/user-attachments/assets/63e37a40-d608-4c1c-8a3d-7d9a161e4966" />\
- **Licensing Assignment:** Assign the appropriate M365 license tier (e.g., E3/Business Premium with Copilot) based on department requirements.
  - Assign a Microsoft 365 license to the new user
  - Confirm access to core productivity and collaboration services, including Microsoft Teams, Outlook, and Microsoft 365 apps
  - Review the included services and the new user info
  - Click Finish adding
<img width="923" height="547" alt="Screenshot 2026-12-02 085129" src="https://github.com/user-attachments/assets/149c8d21-a2fb-4f04-8249-13727aba00b6" />
<img width="923" height="547" alt="Screenshot 2026-12-02 092401" src="https://github.com/user-attachments/assets/6a152a33-3a4c-4525-9b42-62655e7d6d24" />

### Add the User to the Appropriate Group
- In the Microsoft 365 Admin Center, go to *Teams & groups* > *Active teams & groups*
- Select the appropriate group for the employee, such as "Hr" in this example 
- Open the group membership settings and add the new user
- Verify that the user is now a member of the selected group
<img width="923" height="544" alt="Screenshot 2026-12-02 093118" src="https://github.com/user-attachments/assets/3b4a3b7c-8554-48da-9173-3804751c93e1" />
<img width="923" height="548" alt="Screenshot 2026-12-02 093301" src="https://github.com/user-attachments/assets/ae4cd6e4-937c-45a5-add0-a3a82dc5486d" />
<img width="923" height="539" alt="Screenshot 2026-12-02 093415" src="https://github.com/user-attachments/assets/3abeb234-7d35-46a9-81ed-273470d6ec9b" />


### Configure Authentication Settings
- In the Microsoft Entra admin center, open the new user account
- Navigate to *Authentication methods*
- Review the user’s current authentication status and confirm setup
- Configure secure initial sign-in methods for the onboarding workflow
<img width="923" height="551" alt="Screenshot 2026-12-02 093825" src="https://github.com/user-attachments/assets/60472168-a333-4489-af9b-ab3d14575051" />
<img width="922" height="556" alt="Screenshot 2026-12-02 094020" src="https://github.com/user-attachments/assets/1b6cf942-aea8-45a9-8dfc-ce2c4204c5ec" />
<img width="926" height="548" alt="Screenshot 2026-12-02 094612" src="https://github.com/user-attachments/assets/2cf6f8fa-4c55-4588-af5c-9ce522fefa5e" />

## Expected Outcome
At the end of this onboarding process:
- The new employee account is successfully created in Entra ID
- A valid Microsoft 365 license is assigned with access to core apps
- Departmental group membership is configured
- The user is prepared to complete secure sign-in and authentication setup
