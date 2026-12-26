# SC-300 labs mapped to Microsoft Learn

## Start here: practice test

### [Launch the SC-300 practice test](https://aka.ms/SC300-PA)

1. Open the link, which goes to AI Skills Navigator, Microsoft's new practice site.
2. Sign in. The test can't be launched until you do.
3. Launch the Practice Assessment.

To see how the real exam screens work, try the [exam sandbox](https://aka.ms/examdemo). Skip the older practice test on Microsoft Learn, which Microsoft no longer updates.

## About this map

Unofficial study notes for this fork, made 2026-12-26. They match each lab to its Microsoft Learn module, using the [study guide](https://learn.microsoft.com/credentials/certifications/resources/study-guides/sc-300) objectives as of 2026-10-28. The labs were last changed 2026-08-13, before those objectives.

Take the practice test first, then work on the areas you miss. For the labs, start with [00](Instructions/Labs/Lab_00_SetUpLabResources.md) (setup), in a trial or developer tenant only.

## Implement and manage user identities (20 to 25%)

| Area | Labs | Learn module | Also read (thin or missing in the labs) |
|---|---|---|---|
| Tenant, users, licenses | [01](Instructions/Labs/Lab_01_ManageUserRoles.md), [02](Instructions/Labs/Lab_02_WorkingWithTenantProperties.md), [03](Instructions/Labs/Lab_03_AssignLicensesToUsersByGroupMembershipAAD.md) | [Initial configuration](https://learn.microsoft.com/training/modules/implement-initial-configuration-of-azure-active-directory/), [identities](https://learn.microsoft.com/training/modules/create-configure-manage-identities/) | |
| External identities | [04](Instructions/Labs/Lab_04_ConfigureExternalCollaborationSettings.md), [05](Instructions/Labs/Lab_05_AddGuestUsersToTheDirectory.md), [06](Instructions/Labs/Lab_06_AddFederatedIdentityProvider.md) | [External identities](https://learn.microsoft.com/training/modules/implement-manage-external-identities/) | [Cross-tenant access](https://learn.microsoft.com/entra/external-id/cross-tenant-access-overview), [cross-tenant sync](https://learn.microsoft.com/entra/identity/multi-tenant-organizations/cross-tenant-synchronization-overview) |
| Hybrid identity | [07](Instructions/Labs/Lab_07_AddHybridIdentityWithAzureADConnect.md) | [Hybrid identity](https://learn.microsoft.com/training/modules/implement-manage-hybrid-identity/) | [Cloud Sync](https://learn.microsoft.com/entra/identity/hybrid/cloud-sync/what-is-cloud-sync) |

## Implement authentication and access management (25 to 30%)

| Area | Labs | Learn module | Also read (thin or missing in the labs) |
|---|---|---|---|
| User authentication | [08](Instructions/Labs/Lab_08_EnableAzureADMultiFactorAuthentication.md), [09](Instructions/Labs/Lab_09_ConfigureAndDeploySelfServicePasswordReset.md), [12](Instructions/Labs/Lab_12_ManageAzureADSmartLockoutValues.md), [15](Instructions/Labs/Lab_15_ConfigureAAD_MultiFactorAuthRegPolicy.md) | [User authentication](https://learn.microsoft.com/training/modules/manage-user-authentication/), [MFA](https://learn.microsoft.com/training/modules/secure-aad-users-with-mfa/) | [Methods policy](https://learn.microsoft.com/entra/identity/authentication/concept-authentication-methods-manage), [Temporary Access Pass](https://learn.microsoft.com/entra/identity/authentication/howto-authentication-temporary-access-pass), [registration campaigns](https://learn.microsoft.com/entra/identity/authentication/how-to-mfa-registration-campaign), [Entra Kerberos](https://learn.microsoft.com/entra/identity/authentication/kerberos) |
| Conditional Access | [13](Instructions/Labs/Lab_13_ImplementAndTestAConditionalAccessPolicy.md) | [Conditional Access](https://learn.microsoft.com/training/modules/plan-implement-administer-conditional-access/) | [Authentication context](https://learn.microsoft.com/entra/identity/conditional-access/concept-conditional-access-cloud-apps#authentication-context), [protected actions](https://learn.microsoft.com/entra/identity/role-based-access-control/protected-actions-overview), [policy templates](https://learn.microsoft.com/entra/identity/conditional-access/concept-conditional-access-policy-common), [device filters](https://learn.microsoft.com/entra/identity/conditional-access/concept-condition-filters-for-devices), [compliant devices](https://learn.microsoft.com/entra/identity/conditional-access/policy-all-users-device-compliance) |
| ID Protection | [14](Instructions/Labs/Lab_14_EnableSignRiskPolicy.md) | [ID Protection](https://learn.microsoft.com/training/modules/manage-azure-active-directory-identity-protection/) | |
| Global Secure Access | None | [Global Secure Access](https://learn.microsoft.com/training/modules/deploy-configure-microsoft-entra-global-secure-access/) | [Traffic profiles](https://learn.microsoft.com/entra/global-secure-access/concept-traffic-forwarding), [Private Access](https://learn.microsoft.com/entra/global-secure-access/concept-private-access) |

## Plan and implement workload identities (20 to 25%)

| Area | Labs | Learn module | Also read (thin or missing in the labs) |
|---|---|---|---|
| Managed identities, Azure access | [10](Instructions/Labs/Lab_10_AzureADAuthenticationForWindowsAndLinuxVM.md), [16](Instructions/Labs/Lab_16_UsingAzureKeyVaultForManagedIdentities.md) | [Azure resource access](https://learn.microsoft.com/training/modules/implement-access-management-for-azure-resources/) | [Managed service accounts](https://learn.microsoft.com/entra/architecture/service-accounts-group-managed) |
| Enterprise apps | [19](Instructions/Labs/Lab_19_RegisterAnApplication.md), [20](Instructions/Labs/Lab_20_ImplementAccessManagementForApps.md), [21](Instructions/Labs/Lab_21_GrantTenantWideAdminConsentToAnApplication.md) | [Plan app SSO](https://learn.microsoft.com/training/modules/plan-design-integration-of-enterprise-apps-for-sso/), [monitor enterprise apps](https://learn.microsoft.com/training/modules/implement-monitor-integration-of-enterprise-apps-for-sso/), [app registration](https://learn.microsoft.com/training/modules/implement-app-registration/) | [User consent](https://learn.microsoft.com/entra/identity/enterprise-apps/configure-user-consent), [Application Proxy](https://learn.microsoft.com/entra/identity/app-proxy/overview-what-is-app-proxy) |
| Defender for Cloud Apps | [17](Instructions/Labs/Lab_17_DefenderForCloudAppsDiscoveryAndRestrictions.md), [18](Instructions/Labs/Lab_18_DefenderForCloudAppsAccessPolicies.md) | [Plan app SSO](https://learn.microsoft.com/training/modules/plan-design-integration-of-enterprise-apps-for-sso/) (units 2, 3, 8), [Conditional Access](https://learn.microsoft.com/training/modules/plan-implement-administer-conditional-access/) (unit 8) | [App control](https://learn.microsoft.com/defender-cloud-apps/proxy-intro-aad), [session policies](https://learn.microsoft.com/defender-cloud-apps/session-policy-aad), [OAuth app policies](https://learn.microsoft.com/defender-cloud-apps/app-permission-policy) |

## Plan and automate identity governance (20 to 25%)

| Area | Labs | Learn module | Also read (thin or missing in the labs) |
|---|---|---|---|
| Entitlement management | [22](Instructions/Labs/Lab_22_CreateAndManageACatalogOfResourcesInAADEntitlementManagement.md), [24](Instructions/Labs/Lab_24_ManageTheLifecycleOfExternalUsersInAADIdentityGovernanceSettings%20.md), [23](Instructions/Labs/Lab_23_AddTermsOfUseAcceptanceReporting.md) | [Entitlement management](https://learn.microsoft.com/training/modules/plan-implement-entitlement-management/) | [Build an access package](https://learn.microsoft.com/entra/id-governance/entitlement-management-access-package-first), [connected organizations](https://learn.microsoft.com/entra/id-governance/entitlement-management-organization), [external users](https://learn.microsoft.com/entra/id-governance/entitlement-management-external-users) |
| Access reviews | [25](Instructions/Labs/Lab_25_CreatingAccessReviewsForUsers.md), [22](Instructions/Labs/Lab_22_CreateAndManageACatalogOfResourcesInAADEntitlementManagement.md) (task 5) | [Access reviews](https://learn.microsoft.com/training/modules/plan-implement-manage-access-review/) | [Review settings](https://learn.microsoft.com/entra/id-governance/create-access-review), [completing a review](https://learn.microsoft.com/entra/id-governance/complete-access-review) |
| Privileged Identity Management (PIM) | [11](Instructions/Labs/Lab_11_AssignAzureResourceRolesInPrivilegedIdentityManagement.md), [26](Instructions/Labs/Lab_26_ConfigurePrivilegedIdentityManagementForAADRoles.md) | [Privileged access](https://learn.microsoft.com/training/modules/plan-implement-privileged-access/), [PIM for Groups](https://learn.microsoft.com/entra/id-governance/privileged-identity-management/concept-pim-for-groups) | |
| Monitoring | [27](Instructions/Labs/Lab_27_MicrosoftSentinelKustoQueries.md), [28](Instructions/Labs/Lab_28_MonitorIdentitySecureScore.md) | [Monitor Entra ID](https://learn.microsoft.com/training/modules/monitor-maintain-azure-active-directory/) | [Diagnostic settings](https://learn.microsoft.com/entra/identity/monitoring-health/howto-configure-diagnostic-settings) |

## Where the labs are out of date

| Lab | What it teaches | What to know now |
|---|---|---|
| [07](Instructions/Labs/Lab_07_AddHybridIdentityWithAzureADConnect.md) | Entra Connect Sync on Windows Server 2016, with old Azure AD names | Microsoft is [moving customers to Cloud Sync](https://learn.microsoft.com/entra/fundamentals/whats-new#april-2026), which [now syncs devices too](https://learn.microsoft.com/entra/fundamentals/whats-new#september-2026). The exam covers both. |
| [08](Instructions/Labs/Lab_08_EnableAzureADMultiFactorAuthentication.md) | Per-user MFA as its second exercise | Learn Conditional Access for requiring MFA, and the [Authentication methods policy](https://learn.microsoft.com/entra/identity/authentication/concept-authentication-methods-manage) for which methods are allowed. |
| [15](Instructions/Labs/Lab_15_ConfigureAAD_MultiFactorAuthRegPolicy.md) | MFA registration policy only | Registration campaigns are also an exam objective, and [now support passkeys](https://learn.microsoft.com/entra/fundamentals/whats-new#may-2026). |
| [27](Instructions/Labs/Lab_27_MicrosoftSentinelKustoQueries.md) | Sentinel in the Azure portal | Sentinel [moves fully to the Defender portal](https://learn.microsoft.com/azure/sentinel/overview#microsoft-sentinel-in-the-azure-portal-retirement-timeline) after 2027-03-31. |

No lab builds an access package, though it is an exam objective. Do the **Build an access package** tutorial after lab 22.
