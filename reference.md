# Reference
## Organization
<details><summary><code>client.Organization.Delete() -> error</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Permanently delete this Organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Organization.Delete(
    context.TODO(),
)
```
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## OrganizationDetails
<details><summary><code>client.OrganizationDetails.Get() -> myorganization.GetOrganizationDetailsResponseContent</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve details for this Organization, including display name and branding options. To learn more about Auth0 Organizations, read [Organizations](https://auth0.com/docs/manage-users/organizations).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.OrganizationDetails.Get(
    context.TODO(),
)
```
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.OrganizationDetails.Update(request) -> myorganization.UpdateOrganizationDetailsResponseContent</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update details for this Organization, such as display name and branding options. To learn more about Auth0 Organizations, read [Organizations](https://auth0.com/docs/manage-users/organizations).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &myorganization.OrgDetails{
    Name: myorganization.String(
        "testorg",
    ),
    DisplayName: myorganization.String(
        "Test Organization",
    ),
    Branding: &myorganization.OrgBranding{
        LogoURL: myorganization.String(
            "https://example.com/logo.png",
        ),
        Colors: &myorganization.OrgBrandingColors{
            Primary: "#000000",
            PageBackground: "#FFFFFF",
        },
    },
}
client.OrganizationDetails.Update(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `myorganization.UpdateOrganizationDetailsRequestContent` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Organization Configuration
<details><summary><code>client.Organization.Configuration.Get() -> *myorganization.GetConfigurationResponseContent</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve the My Organization API configuration. Returns the `allowed_strategies`, `connection_deletion_behavior`, `organization_deletion_behavior`, and (when enabled) `third_party_client_access` settings. Identifier attributes such as `user_attribute_profile_id` and `connection_profile_id` are not included. Cache this information, as it does not change frequently.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Organization.Configuration.Get(
    context.TODO(),
)
```
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Organization UserStores
<details><summary><code>client.Organization.UserStores.List() -> *myorganization.ListUserStoresResponseContent</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve the user stores for the associated Organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &myorganization.ListOrganizationUserStoresRequestParameters{
    MemberAccessLevel: []*myorganization.OrganizationAccessLevelEnum{
        myorganization.OrganizationAccessLevelEnumNone.Ptr(),
    },
    IsEnabled: myorganization.Bool(
        true,
    ),
}
client.Organization.UserStores.List(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**memberAccessLevel:** `*myorganization.OrganizationAccessLevelEnum` — When present, only connections whose Organization Member Access Level matches one of the provided values are returned. Accepted values are full, limited, readonly and none.
    
</dd>
</dl>

<dl>
<dd>

**isEnabled:** `*bool` — Filter the returned list by enabled status. When `true`, only enabled items are returned; when `false`, only disabled items; when omitted, all items are returned.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Organization Domains
<details><summary><code>client.Organization.Domains.List() -> *myorganization.ListOrganizationDomainsResponseContent</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a list of all pending and verified domains for this Organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &myorganization.ListOrganizationDomainsRequestParameters{
    From: myorganization.String(
        "from",
    ),
    Take: myorganization.Int(
        1,
    ),
}
client.Organization.Domains.List(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**from:** `*string` — An optional cursor from which to start the selection (exclusive).
    
</dd>
</dl>

<dl>
<dd>

**take:** `*int` — Number of results per page. Defaults to 50.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Organization.Domains.Create(request) -> myorganization.CreateOrganizationDomainResponseContent</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a domain for an Auth0 Organization and optionally enable Organization Discovery for members during the user login flow
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &myorganization.CreateOrganizationDomainRequestContent{
    Domain: "acme.com",
}
client.Organization.Domains.Create(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**domain:** `myorganization.OrgDomainName` 
    
</dd>
</dl>

<dl>
<dd>

**useForOrganizationDiscovery:** `*myorganization.OrgDomainUseForOrganizationDiscovery` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Organization.Domains.Get(DomainID) -> myorganization.GetOrganizationDomainResponseContent</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve the details of an Auth0 Organization domain using its unique domain ID, including the domain name and its current verification status.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Organization.Domains.Get(
    context.TODO(),
    "domain_id",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**domainID:** `myorganization.OrgDomainID` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Organization.Domains.Delete(DomainID) -> error</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete an Auth0 Organization domain using its unique domain ID, including all associated details and verification status.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Organization.Domains.Delete(
    context.TODO(),
    "domain_id",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**domainID:** `myorganization.OrgDomainID` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Organization.Domains.Update(DomainID, request) -> myorganization.UpdateOrganizationDomainResponseContent</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update an Auth0 Organization domain. Currently only `use_for_organization_discovery` can be updated. The value must be one of the `allowed_values` configured in the Organization Template.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &myorganization.UpdateOrganizationDomainRequestContent{
    UseForOrganizationDiscovery: true,
}
client.Organization.Domains.Update(
    context.TODO(),
    "domain_id",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**domainID:** `myorganization.OrgDomainID` 
    
</dd>
</dl>

<dl>
<dd>

**useForOrganizationDiscovery:** `bool` — Whether the domain is used for organization discovery. Must be one of the `allowed_values` configured in the Organization Template.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Organization IdentityProviders
<details><summary><code>client.Organization.IdentityProviders.List() -> *myorganization.ListIdentityProvidersResponseContent</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve the comprehensive list of identity providers and their respective configurations associated with an Auth0 Organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &myorganization.ListOrganizationIdentityProvidersRequestParameters{
    MemberAccessLevel: []*myorganization.OrganizationAccessLevelEnum{
        myorganization.OrganizationAccessLevelEnumNone.Ptr(),
    },
    IsEnabled: myorganization.Bool(
        true,
    ),
}
client.Organization.IdentityProviders.List(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**memberAccessLevel:** `*myorganization.OrganizationAccessLevelEnum` — When present, only connections whose Organization Member Access Level matches one of the provided values are returned. Accepted values are full, limited, readonly and none.
    
</dd>
</dl>

<dl>
<dd>

**isEnabled:** `*bool` — Filter the returned list by enabled status. When `true`, only enabled items are returned; when `false`, only disabled items; when omitted, all items are returned.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Organization.IdentityProviders.Create(request) -> myorganization.CreateIdentityProviderResponseContent</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a new enterprise Identity Provider utilizing the specified configuration settings and details for this Auth0 Organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &myorganization.IdpKnownRequest{
    IdpOidcRequest: &myorganization.IdpOidcRequest{
        Strategy: myorganization.IdpOidcRequestStrategyOidc,
        Options: &myorganization.IdpOidcOptionsRequest{
            Type: myorganization.IdpOidcOptionsTypeEnumFrontChannel,
            ClientID: "a8f3b2e7-5d1c-4f9a-8b0d-2e1c3a5b6f7d",
            ClientSecret: myorganization.String(
                "KzQp2sVxR8nTgMjFhYcEWuLoIbDvUoC6A9B1zX7yWqFjHkGrP5sQdLmNp",
            ),
            DiscoveryURL: "https://{yourDomain}/.well-known/openid-configuration",
        },
        Name: "oidcIdp",
        Domains: []string{
            "mydomain.com",
        },
        DisplayName: myorganization.String(
            "OIDC IdP",
        ),
        ShowAsButton: myorganization.Bool(
            true,
        ),
        AssignMembershipOnLogin: myorganization.Bool(
            false,
        ),
        IsEnabled: myorganization.Bool(
            true,
        ),
    },
}
client.Organization.IdentityProviders.Create(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `myorganization.CreateIdentityProviderRequestContent` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Organization.IdentityProviders.Get(IdpID) -> myorganization.GetIdentityProviderResponseContent</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve details of an Identity Provider specified by ID for this Organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Organization.IdentityProviders.Get(
    context.TODO(),
    "idp_id",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idpID:** `myorganization.IdpID` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Organization.IdentityProviders.Delete(IdpID) -> error</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete an Identity Provider specified by ID from this Organization. This will remove the association and delete the underlying Identity Provider. Members will no longer be able to authenticate using this Identity Provider.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Organization.IdentityProviders.Delete(
    context.TODO(),
    "idp_id",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idpID:** `myorganization.IdpID` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Organization.IdentityProviders.Update(IdpID, request) -> myorganization.UpdateIdentityProviderResponseContent</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update the details of an Identity Provider specified by ID for this Organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &myorganization.IdpUpdateKnownRequest{
    IdpOidcUpdateRequest: &myorganization.IdpOidcUpdateRequest{
        DisplayName: myorganization.String(
            "OIDC IdP",
        ),
        ShowAsButton: myorganization.Bool(
            true,
        ),
        AssignMembershipOnLogin: myorganization.Bool(
            false,
        ),
        IsEnabled: myorganization.Bool(
            true,
        ),
        Options: &myorganization.IdpOidcOptionsRequest{
            Type: myorganization.IdpOidcOptionsTypeEnumFrontChannel,
            ClientID: "a8f3b2e7-5d1c-4f9a-8b0d-2e1c3a5b6f7d",
            ClientSecret: myorganization.String(
                "KzQp2sVxR8nTgMjFhYcEWuLoIbDvUoC6A9B1zX7yWqFjHkGrP5sQdLmNp",
            ),
            DiscoveryURL: "https://{yourDomain}/.well-known/openid-configuration",
        },
    },
}
client.Organization.IdentityProviders.Update(
    context.TODO(),
    "idp_id",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idpID:** `myorganization.IdpID` 
    
</dd>
</dl>

<dl>
<dd>

**request:** `myorganization.UpdateIdentityProviderRequestContent` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Organization.IdentityProviders.UpdateAttributes(IdpID, request) -> myorganization.GetIdentityProviderResponseContent</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Refresh the attribute mapping for an Identity Provider specified by ID for this Organization. Mappings are reset to the admin-defined defaults.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := map[string]any{
    "key": "value",
}
client.Organization.IdentityProviders.UpdateAttributes(
    context.TODO(),
    "idp_id",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idpID:** `myorganization.IdpID` 
    
</dd>
</dl>

<dl>
<dd>

**request:** `map[string]any` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Organization.IdentityProviders.Detach(IdpID) -> error</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Remove an Identity Provider specified by ID from this Organization. This only removes the association; the underlying Identity Provider is not deleted. Members will no longer be able to authenticate using this Identity Provider.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Organization.IdentityProviders.Detach(
    context.TODO(),
    "idp_id",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idpID:** `myorganization.IdpID` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Organization Members
<details><summary><code>client.Organization.Members.List() -> *myorganization.ListOrganizationMembersResponseContent</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a list of all members for this Organization. The `roles` field is only included for each member when the token also carries the `read:my_org:member_roles` scope; without that scope the `roles` field is omitted from the response.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &myorganization.ListOrganizationMembersRequestParameters{
    Fields: myorganization.String(
        "fields",
    ),
    IncludeFields: myorganization.Bool(
        true,
    ),
    From: myorganization.String(
        "from",
    ),
    Take: myorganization.Int(
        1,
    ),
    IncludeTotals: myorganization.Bool(
        true,
    ),
}
client.Organization.Members.List(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**fields:** `*string` — Comma-separated list of fields to include or exclude (based on value provided for include_fields) in the result. Leave empty to retrieve all fields.
    
</dd>
</dl>

<dl>
<dd>

**includeFields:** `*bool` — Whether specified fields are to be included (true) or excluded (false). Defaults to true
    
</dd>
</dl>

<dl>
<dd>

**from:** `*string` — An optional cursor from which to start the selection (exclusive).
    
</dd>
</dl>

<dl>
<dd>

**take:** `*int` — Number of results per page. Defaults to 50.
    
</dd>
</dl>

<dl>
<dd>

**includeTotals:** `*bool` — When true, the response includes a 'total' count of items in the result set (reflecting any active filters), along with a 'total_is_capped' flag. The count is best-effort and capped at 1000; when the true size may be larger, 'total_is_capped' is true and 'total' is a lower bound. Omitted when not requested.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Organization.Members.Get(UserID) -> myorganization.GetOrganizationMemberResponseContent</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve details of a member specified by user ID for this Organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &myorganization.GetOrganizationMemberRequestParameters{
    Fields: myorganization.String(
        "fields",
    ),
    IncludeFields: myorganization.Bool(
        true,
    ),
}
client.Organization.Members.Get(
    context.TODO(),
    "user_id",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userID:** `myorganization.OrgMemberID` 
    
</dd>
</dl>

<dl>
<dd>

**fields:** `*string` — Comma-separated list of fields to include or exclude (based on value provided for include_fields) in the result. Leave empty to retrieve all fields.
    
</dd>
</dl>

<dl>
<dd>

**includeFields:** `*bool` — Whether specified fields are to be included (true) or excluded (false). Defaults to true
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Organization Memberships
<details><summary><code>client.Organization.Memberships.DeleteMemberships(request) -> error</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Remove one member from this Organization. The underlying user account is not deleted.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &myorganization.DeleteOrganizationMembershipsRequestParameters{
    Members: []myorganization.OrgMemberID{
        "auth0|1234567890",
    },
}
client.Organization.Memberships.DeleteMemberships(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**members:** `[]myorganization.OrgMemberID` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Organization Invitations
<details><summary><code>client.Organization.Invitations.List() -> *myorganization.ListMembersInvitationsResponseContent</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a list of all member invitations for this Organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &myorganization.ListMemberInvitationsRequestParameters{
    Fields: myorganization.String(
        "fields",
    ),
    IncludeFields: myorganization.Bool(
        true,
    ),
    From: myorganization.String(
        "from",
    ),
    Take: myorganization.Int(
        1,
    ),
    Sort: myorganization.String(
        "sort",
    ),
    IncludeTotals: myorganization.Bool(
        true,
    ),
}
client.Organization.Invitations.List(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**fields:** `*string` — Comma-separated list of fields to include or exclude (based on value provided for include_fields) in the result. Leave empty to retrieve all fields. Note: you cannot filter on ticket_id and this value will only be returned when fields are not filtered.
    
</dd>
</dl>

<dl>
<dd>

**includeFields:** `*bool` — Whether specified fields are to be included (true) or excluded (false). Defaults to true
    
</dd>
</dl>

<dl>
<dd>

**from:** `*string` — An optional cursor from which to start the selection (exclusive).
    
</dd>
</dl>

<dl>
<dd>

**take:** `*int` — Number of results per page. Defaults to 50.
    
</dd>
</dl>

<dl>
<dd>

**sort:** `*string` — Field to sort by. Use field:order where order is 1 for ascending and -1 for descending. Defaults to created_at:-1
    
</dd>
</dl>

<dl>
<dd>

**includeTotals:** `*bool` — When true, the response includes a 'total' count of items in the result set (reflecting any active filters), along with a 'total_is_capped' flag. The count is best-effort and capped at 1000; when the true size may be larger, 'total_is_capped' is true and 'total' is a lower bound. Omitted when not requested.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Organization.Invitations.Create(request) -> myorganization.CreateMemberInvitationResponseContent</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create one or more member invitations for this Organization. If an active invitation already exists for a user, generating a new invitation will automatically revoke any outstanding invitations for that user. Roles specified in the payload will be granted to the user upon acceptance of the invitation.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &myorganization.CreateMemberInvitationRequestContent{
    Invitees: []*myorganization.CreateMemberInvitationInvitee{
        &myorganization.CreateMemberInvitationInvitee{
            Email: "user@example.com",
            Roles: []myorganization.RoleID{
                "rol_0000000000000001",
            },
        },
    },
    Inviter: &myorganization.MemberInvitationInviter{
        Name: myorganization.String(
            "Allison the Admin",
        ),
    },
    IdentityProviderID: myorganization.String(
        "con_2CZPv6IY0gWzDaQJ",
    ),
    TTLSec: myorganization.Int(
        3600,
    ),
}
client.Organization.Invitations.Create(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**auth0CustomDomain:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**invitees:** `[]*myorganization.CreateMemberInvitationInvitee` 
    
</dd>
</dl>

<dl>
<dd>

**inviter:** `*myorganization.MemberInvitationInviter` 
    
</dd>
</dl>

<dl>
<dd>

**identityProviderID:** `*string` — Identity provider identifier. At least one of identity_provider_id or user_store_id must be provided.
    
</dd>
</dl>

<dl>
<dd>

**userStoreID:** `*string` — The user store to route the invitation through. At least one of identity_provider_id or user_store_id must be provided.
    
</dd>
</dl>

<dl>
<dd>

**ttlSec:** `*int` — Number of seconds for which the invitation is valid before expiration. If unspecified or set to 0, this value defaults to 604800 seconds (7 days). Max value: 2592000 seconds (30 days).
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Organization.Invitations.Delete(request) -> error</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Revoke a set of member invitations specified by IDs for this Organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &myorganization.DeleteMemberInvitationsRequestContent{
    Invitations: []myorganization.InvitationID{
        "uinv_0000000000000001",
        "uinv_0000000000000002",
        "uinv_0000000000000003",
    },
}
client.Organization.Invitations.Delete(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**invitations:** `[]myorganization.InvitationID` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Organization.Invitations.Get(InvitationID) -> myorganization.GetMemberInvitationResponseContent</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve details of a member invitation specified by ID for this Organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &myorganization.GetMemberInvitationRequestParameters{
    Fields: myorganization.String(
        "fields",
    ),
    IncludeFields: myorganization.Bool(
        true,
    ),
}
client.Organization.Invitations.Get(
    context.TODO(),
    "invitation_id",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**invitationID:** `myorganization.InvitationID` 
    
</dd>
</dl>

<dl>
<dd>

**fields:** `*string` — Comma-separated list of fields to include or exclude (based on value provided for include_fields) in the result. Leave empty to retrieve all fields. Note: you cannot filter on ticket_id and this value will only be returned when fields are not filtered.
    
</dd>
</dl>

<dl>
<dd>

**includeFields:** `*bool` — Whether specified fields are to be included (true) or excluded (false). Defaults to true
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Organization Roles
<details><summary><code>client.Organization.Roles.List() -> *myorganization.ListRolesResponseContent</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve the list of roles available for binding to members and invitations for this Organization. Only roles made visible to this Organization by the Tenant Admin are returned.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &myorganization.ListRolesRequestParameters{
    From: myorganization.String(
        "from",
    ),
    Take: myorganization.Int(
        1,
    ),
    Name: myorganization.String(
        "name",
    ),
}
client.Organization.Roles.List(
    context.TODO(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**from:** `*string` — An optional cursor from which to start the selection (exclusive).
    
</dd>
</dl>

<dl>
<dd>

**take:** `*int` — Number of results per page. Defaults to 50.
    
</dd>
</dl>

<dl>
<dd>

**name:** `*string` — An optional filter on the name (case-insensitive).
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Organization Configuration IdentityProviders
<details><summary><code>client.Organization.Configuration.IdentityProviders.Get() -> myorganization.GetIdpConfigurationResponseContent</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve the [Connection Profile](https://auth0.com/docs/authenticate/enterprise-connections/connection-profile) for this application. When a User Attribute Profile is configured, each strategy also includes `user_attributes`: the fields an administrator must configure in their identity provider for that strategy, available before an identity provider exists. You should cache this information as it does not change frequently.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Organization.Configuration.IdentityProviders.Get(
    context.TODO(),
)
```
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Organization Configuration IdentityProviderInstructions
<details><summary><code>client.Organization.Configuration.IdentityProviderInstructions.Get(Strategy) -> *myorganization.GetIdentityProviderInstructionsResponseContent</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve the step-by-step instructions a client should render to guide an administrator through creating an identity provider of the given strategy. The response describes an ordered list of pages, each containing an ordered list of content items. Content items are either Markdown prose or a reference to an interactive component the client is responsible for rendering. Instructions do not depend on any existing identity provider, so you should cache this information; it does not change frequently.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &myorganization.GetIdentityProviderInstructionsRequestParameters{
    Locale: myorganization.IdpInstructionsLocaleEnumEn.Ptr(),
}
client.Organization.Configuration.IdentityProviderInstructions.Get(
    context.TODO(),
    myorganization.IdpStrategyEnumAdfs.Ptr(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**strategy:** `*myorganization.IdpStrategyEnum` — The identity provider strategy.
    
</dd>
</dl>

<dl>
<dd>

**locale:** `*myorganization.IdpInstructionsLocaleEnum` — The language the instructions should be returned in. Defaults to `en`. If instructions have not yet been translated into the requested locale, `en` is returned.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Organization Configuration IdentityProviderProvisioningInstructions
<details><summary><code>client.Organization.Configuration.IdentityProviderProvisioningInstructions.Get(Strategy) -> *myorganization.GetIdentityProviderProvisioningInstructionsResponseContent</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve the step-by-step instructions a client should render to guide an administrator through setting up user provisioning for an identity provider of the given strategy. The response describes an ordered list of pages, each containing an ordered list of content items. Content items are either Markdown prose or a reference to an interactive component the client is responsible for rendering; components such as the SCIM endpoint URL and the bearer token are named rather than inlined, because the instructions themselves carry no organization-specific data. Instructions do not depend on any existing identity provider, so you should cache this information; it does not change frequently.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &myorganization.GetIdentityProviderProvisioningInstructionsRequestParameters{
    Locale: myorganization.IdpInstructionsLocaleEnumEn.Ptr(),
}
client.Organization.Configuration.IdentityProviderProvisioningInstructions.Get(
    context.TODO(),
    myorganization.IdpStrategyEnumAdfs.Ptr(),
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**strategy:** `*myorganization.IdpStrategyEnum` — The identity provider strategy.
    
</dd>
</dl>

<dl>
<dd>

**locale:** `*myorganization.IdpInstructionsLocaleEnum` — The language the instructions should be returned in. Defaults to `en`. If instructions have not yet been translated into the requested locale, `en` is returned.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Organization Domains Verify
<details><summary><code>client.Organization.Domains.Verify.Create(DomainID) -> myorganization.StartOrganizationDomainVerificationResponseContent</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Initiate the verification process for a domain specified by ID for this Organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Organization.Domains.Verify.Create(
    context.TODO(),
    "domain_id",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**domainID:** `myorganization.OrgDomainID` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Organization Domains IdentityProviders
<details><summary><code>client.Organization.Domains.IdentityProviders.List(DomainID) -> *myorganization.ListDomainIdentityProvidersResponseContent</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve the list of Identity Providers associated with a domain specified by ID for this Organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Organization.Domains.IdentityProviders.List(
    context.TODO(),
    "domain_id",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**domainID:** `myorganization.OrgDomainID` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Organization IdentityProviders Domains
<details><summary><code>client.Organization.IdentityProviders.Domains.Create(IdpID, request) -> *myorganization.CreateIdpDomainResponseContent</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Associate a domain with an Identity Provider specified by ID for this Organization. The domain must be claimed and verified.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &myorganization.CreateIdpDomainRequestContent{
    Domain: "my-domain.com",
}
client.Organization.IdentityProviders.Domains.Create(
    context.TODO(),
    "idp_id",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idpID:** `myorganization.IdpID` 
    
</dd>
</dl>

<dl>
<dd>

**domain:** `myorganization.OrgDomainName` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Organization.IdentityProviders.Domains.Delete(IdpID, Domain) -> error</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Remove a domain specified by name from an Identity Provider specified by ID for this Organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Organization.IdentityProviders.Domains.Delete(
    context.TODO(),
    "idp_id",
    "domain",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idpID:** `myorganization.IdpID` 
    
</dd>
</dl>

<dl>
<dd>

**domain:** `myorganization.OrgDomainName` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Organization IdentityProviders Provisioning
<details><summary><code>client.Organization.IdentityProviders.Provisioning.Get(IdpID) -> *myorganization.GetIDPProvisioningConfigResponseContent</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve the Provisioning Configuration for an Identity Provider specified by ID for this Organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Organization.IdentityProviders.Provisioning.Get(
    context.TODO(),
    "idp_id",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idpID:** `myorganization.IdpID` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Organization.IdentityProviders.Provisioning.Create(IdpID) -> *myorganization.CreateIDPProvisioningConfigResponseContent</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a new Provisioning Configuration for an Identity Provider specified by ID for this Organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Organization.IdentityProviders.Provisioning.Create(
    context.TODO(),
    "idp_id",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idpID:** `myorganization.IdpID` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Organization.IdentityProviders.Provisioning.Delete(IdpID) -> error</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete the Provisioning Configuration for an Identity Provider specified by ID for this Organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Organization.IdentityProviders.Provisioning.Delete(
    context.TODO(),
    "idp_id",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idpID:** `myorganization.IdpID` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Organization.IdentityProviders.Provisioning.UpdateAttributes(IdpID, request) -> *myorganization.GetIDPProvisioningConfigResponseContent</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Refresh the attribute mapping for the Provisioning Configuration of an Identity Provider specified by ID for this Organization. Mappings are reset to the admin-defined defaults.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := map[string]any{
    "key": "value",
}
client.Organization.IdentityProviders.Provisioning.UpdateAttributes(
    context.TODO(),
    "idp_id",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idpID:** `myorganization.IdpID` 
    
</dd>
</dl>

<dl>
<dd>

**request:** `map[string]any` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Organization IdentityProviders DirectoryProvisioning
<details><summary><code>client.Organization.IdentityProviders.DirectoryProvisioning.Get(IdpID) -> *myorganization.DirectoryProvisioningConfig</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve the Directory Provisioning Configuration for an Identity Provider specified by ID for this Organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Organization.IdentityProviders.DirectoryProvisioning.Get(
    context.TODO(),
    "idp_id",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idpID:** `myorganization.IdpID` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Organization.IdentityProviders.DirectoryProvisioning.Create(IdpID, request) -> *myorganization.CreateDirectoryProvisioningResponseContent</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Start the Google Workspace directory provisioning consent flow for an Identity Provider specified by ID for this Organization. Returns a `provisioning_ticket_url` — an Auth0-hosted ticket URL that the Organization administrator opens in a new tab, which redirects to the Google admin-consent screen to grant access. The directory synchronization configuration is not created at this point — it is created only once consent completes, which is detected by polling `POST /identity-providers/{idp_id}/directory-provisioning/verify`. Calling this endpoint again while a flow is in progress returns the existing ticket URL rather than starting a new one.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := map[string]any{
    "key": "value",
}
client.Organization.IdentityProviders.DirectoryProvisioning.Create(
    context.TODO(),
    "idp_id",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idpID:** `myorganization.IdpID` 
    
</dd>
</dl>

<dl>
<dd>

**request:** `map[string]any` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Organization.IdentityProviders.DirectoryProvisioning.Delete(IdpID) -> error</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete the Directory Provisioning Configuration for an Identity Provider specified by ID for this Organization. Succeeds with 204 even if no Directory Provisioning Configuration exists.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Organization.IdentityProviders.DirectoryProvisioning.Delete(
    context.TODO(),
    "idp_id",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idpID:** `myorganization.IdpID` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Organization.IdentityProviders.DirectoryProvisioning.Update(IdpID, request) -> *myorganization.DirectoryProvisioningConfig</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update the Directory Provisioning Configuration for an Identity Provider specified by ID for this Organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &myorganization.UpdateDirectoryProvisioningRequestContent{
    SynchronizeAutomatically: myorganization.Bool(
        true,
    ),
}
client.Organization.IdentityProviders.DirectoryProvisioning.Update(
    context.TODO(),
    "idp_id",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idpID:** `myorganization.IdpID` 
    
</dd>
</dl>

<dl>
<dd>

**synchronizeAutomatically:** `*bool` — Enable or disable periodic automatic synchronization.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Organization.IdentityProviders.DirectoryProvisioning.Verify(IdpID, request) -> *myorganization.VerifyDirectoryProvisioningResponseContent</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Poll the status of the Google Workspace directory provisioning consent flow for an Identity Provider specified by ID for this Organization, at a minimum interval of 5000 ms. Returns `waiting` until the administrator completes consent, then `complete` once the directory synchronization configuration exists (with automatic synchronization initially disabled).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := map[string]any{
    "key": "value",
}
client.Organization.IdentityProviders.DirectoryProvisioning.Verify(
    context.TODO(),
    "idp_id",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idpID:** `myorganization.IdpID` 
    
</dd>
</dl>

<dl>
<dd>

**request:** `map[string]any` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Organization IdentityProviders Tests
<details><summary><code>client.Organization.IdentityProviders.Tests.Create(IdpID, request) -> *myorganization.CreateIdpTestResponseContent</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Start a test of an Identity Provider specified by ID for this Organization. The test is created with status `in_progress`. Open the returned `test_url` to sign in with the Identity Provider; once sign-in completes, the status changes to `success` or `error`. If sign-in is not completed, the test remains `in_progress` until it expires. Retrieve the result by polling `GET /identity-providers/{idp_id}/tests/{test_id}`. Tests expire at `expires_at` and are then no longer available. Each call starts a new test; to retry a test (for example, if the URL expired or the tab was blocked), call this endpoint again. Only one test is kept per Identity Provider in the Organization: starting a test replaces the previous one, whose `id` and `test_url` stop working.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := map[string]any{
    "key": "value",
}
client.Organization.IdentityProviders.Tests.Create(
    context.TODO(),
    "idp_id",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idpID:** `myorganization.IdpID` 
    
</dd>
</dl>

<dl>
<dd>

**request:** `map[string]any` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Organization.IdentityProviders.Tests.Get(IdpID, TestID) -> *myorganization.GetIdpTestResponseContent</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve an Identity Provider test specified by ID, as returned by `POST /identity-providers/{idp_id}/tests`. Clients should poll at an interval of approximately 5000 ms until a terminal status (`success` or `error`) is returned. Tests expire at `expires_at`; once a test expires, or is replaced because a newer test was started for the same Identity Provider, this endpoint returns `404`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Organization.IdentityProviders.Tests.Get(
    context.TODO(),
    "idp_id",
    "test_id",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idpID:** `myorganization.IdpID` 
    
</dd>
</dl>

<dl>
<dd>

**testID:** `myorganization.IdpTestID` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Organization IdentityProviders Provisioning SCIMTokens
<details><summary><code>client.Organization.IdentityProviders.Provisioning.SCIMTokens.List(IdpID) -> *myorganization.ListIdpProvisioningSCIMTokensResponseContent</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a list of [SCIM tokens](https://auth0.com/docs/authenticate/protocols/scim/configure-inbound-scim#scim-endpoints-and-tokens) for the Provisioning Configuration of an Identity Provider specified by ID for this Organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Organization.IdentityProviders.Provisioning.SCIMTokens.List(
    context.TODO(),
    "idp_id",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idpID:** `myorganization.IdpID` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Organization.IdentityProviders.Provisioning.SCIMTokens.Create(IdpID, request) -> myorganization.CreateIdpProvisioningSCIMTokenResponseContent</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a new SCIM token for the Provisioning Configuration of an Identity Provider specified by ID for this Organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &myorganization.CreateIdpProvisioningSCIMTokenRequestContent{
    TokenLifetime: myorganization.Int(
        86400,
    ),
}
client.Organization.IdentityProviders.Provisioning.SCIMTokens.Create(
    context.TODO(),
    "idp_id",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idpID:** `myorganization.IdpID` 
    
</dd>
</dl>

<dl>
<dd>

**tokenLifetime:** `*int` — Lifetime of the token in seconds. If omitted, the connection profile's default expiry applies, or its maximum allowed expiry if no default is set; if neither is set, the token does not expire. Set to null for a non-expiring token; this is rejected if the connection profile sets a maximum allowed expiry.
    
</dd>
</dl>

<dl>
<dd>

**scopes:** `[]myorganization.IdentityProvidersConfigProvisioningConfigurationSCIMTokensScopesEnum` — The scopes of the token. Must be a subset of the scopes allowed by the connection profile. Defaults to all the scopes allowed by the connection profile.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Organization.IdentityProviders.Provisioning.SCIMTokens.Get(IdpID, IdpSCIMTokenID) -> myorganization.GetIdpProvisioningSCIMTokenResponseContent</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve the metadata of a SCIM token specified by token ID for the Provisioning Configuration of an Identity Provider specified by ID for this Organization. The token value is never returned.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Organization.IdentityProviders.Provisioning.SCIMTokens.Get(
    context.TODO(),
    "idp_id",
    "idp_scim_token_id",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idpID:** `myorganization.IdpID` 
    
</dd>
</dl>

<dl>
<dd>

**idpSCIMTokenID:** `myorganization.IdpProvisioningSCIMTokenID` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Organization.IdentityProviders.Provisioning.SCIMTokens.Delete(IdpID, IdpSCIMTokenID) -> error</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Revoke a SCIM token specified by token ID for the Provisioning Configuration of an Identity Provider specified by ID for this Organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Organization.IdentityProviders.Provisioning.SCIMTokens.Delete(
    context.TODO(),
    "idp_id",
    "idp_scim_token_id",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idpID:** `myorganization.IdpID` 
    
</dd>
</dl>

<dl>
<dd>

**idpSCIMTokenID:** `myorganization.IdpProvisioningSCIMTokenID` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Organization Invitations Roles
<details><summary><code>client.Organization.Invitations.Roles.List(InvitationID) -> *myorganization.GetMemberInvitationRolesResponseContent</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve the roles assigned to a member invitation specified by ID for this Organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Organization.Invitations.Roles.List(
    context.TODO(),
    "invitation_id",
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**invitationID:** `myorganization.InvitationID` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Organization Members Roles
<details><summary><code>client.Organization.Members.Roles.List(UserID) -> *myorganization.GetOrganizationMemberRolesResponseContent</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a list of roles assigned to a member specified by ID for this Organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &myorganization.ListOrgMemberRolesRequestParameters{
    From: myorganization.String(
        "from",
    ),
    Take: myorganization.Int(
        1,
    ),
}
client.Organization.Members.Roles.List(
    context.TODO(),
    "user_id",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userID:** `myorganization.OrgMemberID` 
    
</dd>
</dl>

<dl>
<dd>

**from:** `*string` — An optional cursor from which to start the selection (exclusive).
    
</dd>
</dl>

<dl>
<dd>

**take:** `*int` — Number of results per page. Defaults to 50.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Organization.Members.Roles.Assign(UserID, request) -> error</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Assign roles to a member specified by ID for this Organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &myorganization.OrganizationMemberRolesChangeRequestContent{
    RoleIDs: []myorganization.RoleID{
        "rol_SO2j0sFo9NFa3F9w",
    },
}
client.Organization.Members.Roles.Assign(
    context.TODO(),
    "user_id",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userID:** `myorganization.OrgMemberID` 
    
</dd>
</dl>

<dl>
<dd>

**request:** `*myorganization.OrganizationMemberRolesChangeRequestContent` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Organization.Members.Roles.Unassign(UserID, request) -> error</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Remove roles from a member specified by ID for this Organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &myorganization.OrganizationMemberRolesChangeRequestContent{
    RoleIDs: []myorganization.RoleID{
        "rol_SO2j0sFo9NFa3F9w",
    },
}
client.Organization.Members.Roles.Unassign(
    context.TODO(),
    "user_id",
    request,
)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userID:** `myorganization.OrgMemberID` 
    
</dd>
</dl>

<dl>
<dd>

**request:** `*myorganization.OrganizationMemberRolesChangeRequestContent` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

