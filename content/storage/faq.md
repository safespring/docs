FAQ
======

??? question faq "Can I limit S3 credentials to one bucket and deny specific actions?"

    <span id="can-i-limit-s3-credentials-to-one-bucket"></span>

    Yes, but the credentials must not belong to the project that owns the bucket.
    Credentials in the owning project always have full control over its buckets,
    including the bucket policy itself.

    Keep your buckets and data in your main project. Give your servers
    credentials that come from outside that project, then add a bucket policy to
    each bucket that:

    - allows those credentials only the actions they need, such as listing,
      reading and uploading objects
    - explicitly denies the actions they must never perform, such as changing the
      bucket's configuration or removing data

    Since the restricted credentials do not own the bucket, they cannot change or
    remove the policy. You apply and adjust the policy yourselves from the main
    project.

    The restricted credentials can come from local S3 users or from an extra
    project, both set up by Safespring on request. See
    [Local S3 users or an extra project?](#local-s3-users-or-an-extra-project)

    For how to write and apply bucket policies, and how to access a bucket in
    another project, see [S3 Advanced Features](s3-advanced.md).

??? question faq "Why can't I restrict keys within the same project?"

    <span id="why-cant-i-restrict-keys-within-the-same-project"></span>

    Each project has one S3 account. All users in the project get their own EC2
    credentials, but every key pair gives access to the same S3 account, which
    owns the project's buckets.

    The owner can always change or remove a bucket policy. A deny rule aimed at
    the owner can therefore be removed by the same credentials it is meant to
    restrict. Separate users in the same project give you separate keys to rotate
    or revoke, but not separate permissions.

??? question faq "Local S3 users or an extra project?"

    <span id="local-s3-users-or-an-extra-project"></span>

    **Local S3 users.** Safespring creates one local S3 user per server key and
    hands the keys over to you. Each key is its own identity, so each server can
    be given its own permissions and limited to its own bucket. New keys and key
    rotation are handled by Safespring.

    **An extra project.** Safespring creates an extra project where you fetch EC2
    credentials yourselves and rotate them when needed. All keys in a project get
    the same permissions in the bucket policy, so you need one extra project per
    access profile. For example, if five servers share one type of access and two
    servers need another, you need two extra projects.

    | | Local S3 users | Extra project |
    | --- | --- | --- |
    | Permissions | Per key | Per project |
    | Who creates and rotates keys | Safespring | You |
    | Best for | Separate access per server | Groups of servers that share the same access |
