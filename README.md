# Keycloak Connector

A comprehensive [MidPoint](https://github.com/Evolveum/midpoint) connector for [Keycloak](https://keycloak.org) that enables seamless identity management integration between Keycloak and MidPoint Identity Management systems.

## Overview

This connector provides a bridge between MidPoint and Keycloak, allowing MidPoint to manage Keycloak identities, groups, clients, and client roles through Keycloak's Admin REST API. It enables centralized identity governance and lifecycle management across your Keycloak instances.

### Key Integration Benefits

- **Centralized Identity Management**: Manage Keycloak users from MidPoint's unified identity governance platform
- **Automated Provisioning**: Automatic user and group provisioning/deprovisioning in Keycloak
- **Role Management**: Comprehensive client and client role management capabilities
- **Password Synchronization**: Secure password management and synchronization
- **Audit and Compliance**: Full audit trail through MidPoint for Keycloak operations

## Supported Object Types and Operations

### Users
- **Create/Update/Delete**: Full user lifecycle management
- **Attributes**: username, email, firstName, lastName, custom attributes
- **Password Management**: Set/update passwords with optional reset API
- **Account Control**: Enable/disable user accounts
- **Group Membership**: Manage user group associations

### Groups
- **Create/Update/Delete**: Complete group management
- **Hierarchical Structure**: Support for parent/child group relationships
- **Attributes**: name, path, custom attributes
- **Member Management**: Associate users with groups

### Clients (Applications)
- **Create/Update/Delete**: Manage Keycloak clients/applications
- **Protocol Support**: OpenID Connect (OIDC) and SAML clients
- **Configuration**: redirectUris, adminUrl, baseUrl, client secrets
- **Access Control**: publicClient, serviceAccounts, bearerOnly settings

### Client Roles
- **Create/Update/Delete**: Manage roles within specific clients
- **Role Assignment**: Associate roles with users and groups
- **Custom Attributes**: Support for role-specific attributes

## Capabilities Matrix

| Capability | Support | Description |
|------------|---------|-------------|
| **Schema Discovery** | ✅ YES | Automatic discovery of Keycloak object schemas |
| **Provisioning** | ✅ YES | Create, Update, Delete operations for all object types |
| **Live Synchronization** | ❌ NO | Real-time sync not supported |
| **Password Management** | ✅ YES | Set/update passwords with security options |
| **Account Activation** | ✅ YES | Enable/disable user accounts |
| **Script Execution** | ❌ NO | Custom scripts not supported |
| **Paging Support** | ✅ YES | Configurable page size for large datasets |
| **Proxy Support** | ✅ YES | HTTP proxy configuration available |
| **gRPC Support** | ✅ YES | Optional gRPC protocol support |

## Prerequisites

- **Java**: JDK 11 or higher
- **MidPoint**: Compatible with versions 4.0, 4.4, and 4.8
- **Keycloak**: Any recent version with Admin REST API enabled
- **Network Access**: Connectivity from MidPoint to Keycloak server
- **Keycloak Client**: Configured client with appropriate permissions

## Installation

### 1. Build the Connector

```bash
# Clone the repository
git clone https://github.com/openstandia/connector-keycloak.git
cd connector-keycloak

# Build with Maven
mvn clean install

# For specific MidPoint versions:
mvn clean install -P midpoint48  # For MidPoint 4.8
mvn clean install -P midpoint44  # For MidPoint 4.4
mvn clean install -P midpoint40  # For MidPoint 4.0
```

After successful build, find `connector-keycloak-*.jar` in the `target` directory.

### 2. Deploy to MidPoint

1. Copy the JAR file to your MidPoint's `icf-connectors` directory
2. Restart MidPoint to load the connector
3. The connector will appear as "NRI OpenStandia Keycloak Connector" in MidPoint

## Configuration

### Authentication Methods

The connector supports two authentication methods:

#### 1. Username/Password Authentication
```xml
<serverUrl>https://your-keycloak.com/auth</serverUrl>
<username>admin</username>
<password>admin-password</password>
<clientId>admin-cli</clientId>
<realmName>master</realmName>
<targetRealmName>your-target-realm</targetRealmName>
```

#### 2. Client Credentials Authentication
```xml
<serverUrl>https://your-keycloak.com/auth</serverUrl>
<clientId>your-client-id</clientId>
<clientSecret>your-client-secret</clientSecret>
<realmName>your-realm</realmName>
<targetRealmName>your-target-realm</targetRealmName>
```

### Complete Configuration Reference

| Parameter | Required | Description | Example |
|-----------|----------|-------------|---------|
| `serverUrl` | ✅ | Keycloak server URL | `https://keycloak.example.com/auth` |
| `username` | ⚠️ | Admin username (for password auth) | `admin` |
| `password` | ⚠️ | Admin password (for password auth) | `********` |
| `clientId` | ✅ | Client ID for authentication | `admin-cli` or `your-client` |
| `clientSecret` | ⚠️ | Client secret (for client credentials) | `********` |
| `realmName` | ✅ | Realm for authentication | `master` |
| `targetRealmName` | ✅ | Target realm for operations | `your-realm` |
| `userAttributes` | ❌ | Custom user attributes (comma-separated) | `department,location:multivalued` |
| `groupAttributes` | ❌ | Custom group attributes (comma-separated) | `description,type` |
| `clientAttributes` | ❌ | Custom client attributes (comma-separated) | `environment,team` |
| `queryPageSize` | ❌ | Page size for queries (default: 100) | `50` |
| `passwordResetAPIEnabled` | ❌ | Use password reset API (default: false) | `true` |
| `grpcEnabled` | ❌ | Enable gRPC support (default: false) | `true` |
| `grpcHost` | ❌ | gRPC server hostname | `keycloak.example.com` |
| `grpcPort` | ❌ | gRPC server port | `9090` |
| `httpProxyHost` | ❌ | HTTP proxy hostname | `proxy.example.com` |
| `httpProxyPort` | ❌ | HTTP proxy port | `8080` |
| `httpProxyUser` | ❌ | HTTP proxy username | `proxy-user` |
| `httpProxyPassword` | ❌ | HTTP proxy password | `********` |

⚠️ = Required for specific authentication methods

### Keycloak Client Setup

#### For Admin CLI (Username/Password)
```bash
# Use the built-in admin-cli client
# Ensure your admin user has realm-admin role for target realm
```

#### For Service Account (Client Credentials)
1. Create a new client in Keycloak
2. Set "Access Type" to "confidential"
3. Enable "Service Accounts Enabled"
4. In "Service Account Roles", assign appropriate realm-admin roles
5. Use the client credentials in connector configuration

### Custom Attributes

Define custom attributes for enhanced object management:

```xml
<!-- User custom attributes -->
<userAttributes>department,costCenter,manager:multivalued</userAttributes>

<!-- Group custom attributes -->
<groupAttributes>description,type,owner</groupAttributes>

<!-- Client custom attributes -->
<clientAttributes>environment,application,team</clientAttributes>
```

Use `:multivalued` suffix for attributes that can have multiple values.

## Advanced Configuration

### Password Reset API

Enable for enhanced security (passwords not logged in admin events):

```xml
<passwordResetAPIEnabled>true</passwordResetAPIEnabled>
```

**Pros**: Raw passwords not recorded in Keycloak admin events  
**Cons**: Password updates are executed as separate operations

### gRPC Support

For improved performance with large datasets:

```xml
<grpcEnabled>true</grpcEnabled>
<grpcHost>keycloak.example.com</grpcHost>
<grpcPort>9090</grpcPort>
```

**Note**: Requires `keycloak-grpc` extension installed on Keycloak server.

### Proxy Configuration

For environments requiring HTTP proxy:

```xml
<httpProxyHost>proxy.company.com</httpProxyHost>
<httpProxyPort>8080</httpProxyPort>
<httpProxyUser>proxy-user</httpProxyUser>
<httpProxyPassword>proxy-password</httpProxyPassword>
```

## Usage Examples

### Basic User Provisioning

The connector automatically handles user lifecycle operations when configured in MidPoint:

- **Create**: New users created in MidPoint are provisioned to Keycloak
- **Update**: User attribute changes sync to Keycloak
- **Delete**: User deletion in MidPoint removes Keycloak account
- **Disable**: Account deactivation syncs to Keycloak

### Group Management

- **Hierarchical Groups**: Supports nested group structures
- **Group Membership**: Automatic user-group association management
- **Custom Attributes**: Extend groups with organization-specific data

### Client and Role Management

- **Application Onboarding**: Automate client creation for new applications
- **Role-Based Access**: Manage client roles and assignments
- **Configuration Management**: Centralized client configuration control

## Troubleshooting

### Common Issues

#### Authentication Failures
```
Error: 401 Unauthorized
```
**Solution**: Verify credentials and client permissions. Ensure the client has `realm-admin` role for the target realm.

#### Connection Issues
```
Error: Connection timeout
```
**Solution**: Check network connectivity and firewall rules. Verify `serverUrl` is correct and accessible.

#### Schema Discovery Failures
```
Error: Unable to discover schema
```
**Solution**: Ensure the client has proper permissions to read realm metadata.

### Debug Configuration

Enable debug logging in MidPoint:

```xml
<logger>
    <category>jp.openstandia.connector.keycloak</category>
    <level>DEBUG</level>
</logger>
```

### Validation Checklist

- [ ] Keycloak server is accessible from MidPoint
- [ ] Client credentials are correct and have proper permissions
- [ ] Target realm exists and is accessible
- [ ] Network firewall allows connections
- [ ] MidPoint can resolve Keycloak hostname

## Version Compatibility

| Connector Version | MidPoint Version | Keycloak Version | Java Version |
|-------------------|------------------|------------------|--------------|
| 1.1.7+ | 4.8.x | 24.0+ | 11+ |
| 1.1.x | 4.4.x, 4.8.x | 20.0+ | 11+ |
| 1.0.x | 4.0.x, 4.4.x | 15.0+ | 11+ |

## Security Considerations

- **Credentials**: Store sensitive configuration in MidPoint's encrypted storage
- **Network**: Use HTTPS for all Keycloak communications
- **Permissions**: Follow principle of least privilege for client permissions
- **Monitoring**: Enable audit logging for all connector operations

## Support and Development

- **Repository**: [https://github.com/openstandia/connector-keycloak](https://github.com/openstandia/connector-keycloak)
- **Issues**: Report bugs and feature requests via GitHub Issues
- **License**: Apache License 2.0
- **Developer**: Nomura Research Institute, Ltd.

## Contributing

Contributions are welcome! Please:

1. Fork the repository
2. Create a feature branch
3. Submit a pull request with tests
4. Follow existing code style and conventions

## License

Licensed under the [Apache License 2.0](/LICENSE).
