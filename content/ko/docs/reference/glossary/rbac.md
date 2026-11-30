---
title: RBAC(역할 기반 액세스 제어) (원문, RBAC (Role-Based Access Control))
id: rbac
full_link: /docs/reference/access-authn-authz/rbac/
short_description: >
  인가 결정을 관리하며, 운영자가 쿠버네티스 API를 통해서 동적으로 액세스 정책을 설정하게 한다.

aka: 
tags:
- security
- fundamental
---
 인가 결정을 관리하며, 운영자가 {{< glossary_tooltip text="쿠버네티스 API" term_id="kubernetes-api" >}}를 통해서 동적으로 액세스 정책을 설정하게 해준다.

<!--more--> 

RBAC은 네 가지 종류의 쿠버네티스 오브젝트를 사용한다.

Role
: 특정 네임스페이스 안에서의 퍼미션(permission) 규칙을 정의한다.

ClusterRole
: 클러스터 전체에 대한 퍼미션 규칙을 정의한다.

RoleBinding
: 역할에 정의된 퍼미션을 특정 네임스페이스 안의 사용자 집합에 부여한다.

ClusterRoleBinding
: 역할에 정의된 퍼미션을 클러스터 전체에 걸쳐 사용자 집합에 부여한다.

더 자세한 정보는 [RBAC](/docs/reference/access-authn-authz/rbac/) 문서를 참고한다.
