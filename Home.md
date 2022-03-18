# Introduction

The goal is to built a tool to analyse the telemetry during a live session and acces to previous sessions.

For now, the project wil focus on data-collection and processing.

---

```c#
String base     = 'https://livetiming.formula1.com/';
String event    = '/{YYYY}/{YYYY-MM-DD}_{EventName}/{YYYY-MM-DD}_{Session}/';
String topic    = '{topic}.{filetype}';
String static   = base + 'static' + event + topic;
```

## Data available:
1. 