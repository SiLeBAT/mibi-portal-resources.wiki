## Diagnostic logging
(Please note: This article does not cover Audit logging i.e. logging as a Business requirement to capture business relevant events)

Diagnostic logging can be broadly divided into 2 types:
  - Software trace: to be consumed by a developer mostly during the development
  stage of a software life-cycle
  - Event logging: to be consumed by a System administrator during the
  maintenance stage of a software life-cycle.

Note that some logs may fall into a grey area somewhere between the two.
The relevant wikipedia entry gives a good introduction to the two types of
Diagnostic logging: https://en.wikipedia.org/wiki/Tracing_(software).

Software tracing should ideally be solved using Aspect-oriented programming or decorators, or any way which does not pollute the domain specific code too much.  Event logging, which has a higher dependency on context, should not be handled in this generic fashion.

For the most part, logging should adhere to the principles outlined in this article:
https://www.javacodegeeks.com/2011/01/10-tips-proper-application-logging.html

### Log Levels
|Level|Priority|Colour|Use case|
|-----|--------|------|--------|
|0|error|red||
|1|warn|yellow||
|2|info|green||
|3|verbose|cyan||
|4|debug|blue||
|5|trace|magenta||