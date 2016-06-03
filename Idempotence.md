# Introduction

Idempotency in this context means that an event projected multiple times doesn't cause an observable side effect beyond the initial projection of that event.

## Natural idempotence

Some operations are naturally idempotent. Let's look at some examples.
