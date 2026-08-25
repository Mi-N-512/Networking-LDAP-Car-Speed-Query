# LDAP Car Speed Query Client

A low-level LDAP client that connects to a local OpenLDAP server over TCP and searches an automobile directory by car name. The client implements the required LDAP messages and BER encoding/parsing itself, then displays the selected car's maximum speed.

## Requirements

- .NET 8 SDK
- OpenLDAP reachable at `127.0.0.1:389`
- Anonymous LDAP searches enabled for `ou=Automobiles,dc=nodomain`
- `ldapadd` or another LDAP administration tool to load the sample entries

## Setup and run

1. Configure a local OpenLDAP directory with the suffix `dc=nodomain`.
2. Load the sample automobile entries:

   ```bash
   ldapadd -x -D "cn=admin,dc=nodomain" -W -f cars.ldif
   ```

3. Build and start the client:

   ```bash
   dotnet restore
   dotnet run
   ```

4. Enter a full car name such as `Lotus Elise`; enter `quit` to exit.

Administrator credentials are deliberately not stored in this repository. The client itself performs an anonymous bind.

## Project structure

- `LDAPClient.cs` — TCP transport, LDAP operations, and BER encoding/decoding.
- `cars.ldif` — required sample automobile directory entries.
- `Prac5.csproj` — .NET 8 project configuration.

## Category

Computer Networks — Directory Services and LDAP
