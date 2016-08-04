# Introduction

Idempotency in this context means that a message projected multiple times doesn't cause an observable side effect beyond the initial projection of that message.

## Natural idempotence

Some operations are naturally idempotent. Let's look at some examples.
