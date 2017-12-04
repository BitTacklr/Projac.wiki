| Breaking | Description | Reason |
|----|----|----|
| YES | `Projac` package split into `Projac.Sql`, `Projac.SqlClient`, `Projac.SQLite` | Rectifying historical decisions |
| YES | `Projac.Connector` package renamed to `Projac` | Rectifying historical decisions |
| YES | `AnonymousConnectedProjection` became `AnonymousProjection`, `AnonymousConnectedProjectionBuilder` became `AnonymousProjectionBuilder`, `ConnectedProjection` became `Projection`, `ConnectedProjectionHandler` became `ProjectionHandler`, `ConnectedProjectionHandlerEnumerator` became `ProjectionHandlerEnumerator`, `ConnectedProjectionHandlerResolver` became `ProjectionHandlerResolver`, `ConnectedProjector` became `Projector`, `ConnectedProjectionScenario` became `ProjectionScenario`, `ConnectedProjectionTestSpecification` became `ProjectionTestSpecification` | Rectifying historical decisions |
| YES | Support for `net45` dropped in favor of `net452` | `net45` is deprecated by Microsoft itself |
| NO | Support for `netstandard2.0` and `net46` | Modernization |