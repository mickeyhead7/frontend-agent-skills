---
name: graphql
description: Defines how GraphQL fragments, queries, mutations, and subscriptions should be structured and formatted
---

GraphQL fragments, queries, mutations, and subscriptions can be used in multiple places throughout an application. They should be formatted in a uniform format.

Operations live in the `graphql` folder, as defined in [`folder-structure`](./folder-structure.md). Mocks are covered in [`graphql-mocks`](./graphql-mocks.md).

# Naming convention

GraphQL operations and fragments should be named in the following format. Do not add a `Query`, `Mutation`, `Subscription` or `Fragment` suffix, as type generators apply these:

`{Domain}{Page}_{Object}{Modifier}`

## Key

* `Domain` - Specifies the domain (or team) that the operation belongs to
* `Page` (optional) - Specifies the page/screen that the operation is used on. Omit for global operations
* `_` - A literal underscore separating the `Domain` and `Page` from the `Object`. Always include it, even when `Page` is omitted, e.g. `Auth_UserAvatar`
* `Object` - The object in use
* `Modifier` (optional) - A modifier of the object, e.g. when selecting only certain fields for differing purposes, such as `Avatar` or `Status` for `User`

# GraphQL types

## Fragments

*Always* use fragments. *Never* repeat field selections inline. Fragments let each component declare the data it needs, keep selections consistent wherever the same object is used, and keep cached object shapes predictable.

### Examples

```graphql
# Example of a non-modified `User` page-level object, used on the `Account` page of the `Auth` domain, e.g. to modify multiple account details
fragment AuthAccount_User on User {
  avatar
  dateOfBirth
  firstname
  id
  lastname
  registrationDate
  status
}
```

```graphql
# Example of a modified global `User` object, e.g. for avatar use only
fragment Auth_UserAvatar on User {
  avatar
  firstname
  id
  lastname
}
```

```graphql
# Example of a modified global `User` object, e.g. only certain fields required to check user status
fragment Auth_UserStatus on User {
  id
  status
}
```

## Queries

*Always* use fragments within queries.

```graphql
# Example to query the `AuthAccount_User` fragment on the `Account` page of the `Auth` domain
query AuthAccount_User {
  user {
    ...AuthAccount_User
  }
}
```

## Mutations

*Always* use fragments within mutation return types.

```graphql
# Example to update the user on the `Account` page of the `Auth` domain
mutation AuthAccount_UserUpdate($firstname: String!, $lastname: String!) {
  updateUser(firstname: $firstname, lastname: $lastname) {
    ...AuthAccount_User
  }
}
```

## Subscriptions

*Always* use fragments within subscriptions.

```graphql
# Example of an `Auth` domain subscription for `Auth_UserAvatar` updates, e.g. live updates for a global header/avatar
subscription Auth_UserAvatar {
  user {
    ...Auth_UserAvatar
  }
}
```
