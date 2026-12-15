# sandbox_telemetry_parse — 2026-12-15 01:13:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2103949 lines=4625
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2054 |
| `process_role_sample` | 2054 |
| `store_fuse_start` | 509 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
| `host_boot_fetch` | 1 |

## schema (key → value types) by kind

### `boot_stage`

| key | types |
|-----|-------|
| `durationMs` | {'int': 4} |
| `kind` | {'str': 4} |
| `stage` | {'str': 4} |

### `egress_tunnel`

| key | types |
|-----|-------|
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

### `host_boot_fetch`

| key | types |
|-----|-------|
| `durationMs` | {'int': 1} |
| `fromVersion` | {'str': 1} |
| `kind` | {'str': 1} |
| `outcome` | {'str': 1} |
| `reason` | {'str': 1} |
| `swapMs` | {'int': 1} |
| `toVersion` | {'str': 1} |

### `memory_sample`

| key | types |
|-----|-------|
| `chromeBrowserPssKb` | {'int': 2054} |
| `chromeGpuPssKb` | {'int': 2054} |
| `chromeOtherPssKb` | {'int': 2054} |
| `chromeProcesses` | {'int': 2054} |
| `chromeProfiles` | {'int': 2054} |
| `chromeRendererMaxPssKb` | {'int': 2054} |
| `chromeRendererPssKb` | {'int': 2054} |
| `chromeRenderers` | {'int': 2054} |
| `chromeTabs` | {'int': 2054} |
| `chromeTabsProbedProfiles` | {'int': 2054} |
| `chromeUtilityPssKb` | {'int': 2054} |
| `desktopPssKb` | {'int': 2054} |
| `hostPssKb` | {'int': 2054} |
| `kind` | {'str': 2054} |
| `memAvailableKb` | {'int': 2054} |
| `memTotalKb` | {'int': 2054} |
| `otherPssKb` | {'int': 2054} |
| `processes` | {'int': 2054} |
| `pssFallbackProcesses` | {'int': 2054} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2054} |
| `boundedLogPssKb` | {'int': 2054} |
| `boxNodeOtherPssKb` | {'int': 2054} |
| `cookiePersistPssKb` | {'int': 2054} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2054} |
| `execDaemonWindowProcesses` | {'int': 2054} |
| `execDaemonWindowPssKb` | {'int': 2054} |
| `kind` | {'str': 2054} |
| `playwrightServerPssKb` | {'int': 2054} |
| `playwrightWorkerPssKb` | {'int': 2054} |
| `sandHostPssKb` | {'int': 2054} |
| `sessionSyncPssKb` | {'int': 2054} |
| `supervisorPssKb` | {'int': 2054} |
| `uaGovernorPssKb` | {'int': 2054} |
| `unrecognizedNodeProcesses` | {'int': 2054} |
| `unrecognizedNodePssKb` | {'int': 2054} |
| `webBotAuthPssKb` | {'int': 2054} |
| `windowRouterPssKb` | {'int': 2054} |
| `xfcePanelPssKb` | {'int': 2054} |
| `xvfbPssKb` | {'int': 2054} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 509} |
| `kind` | {'str': 509} |
| `source` | {'str': 509} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2054 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
