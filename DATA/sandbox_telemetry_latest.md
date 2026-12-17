# sandbox_telemetry_parse — 2026-12-17 10:13:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4626793 lines=10056
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4511 |
| `process_role_sample` | 4511 |
| `store_fuse_start` | 1024 |
| `egress_tunnel` | 5 |
| `boot_stage` | 4 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 4511} |
| `chromeGpuPssKb` | {'int': 4511} |
| `chromeOtherPssKb` | {'int': 4511} |
| `chromeProcesses` | {'int': 4511} |
| `chromeProfiles` | {'int': 4511} |
| `chromeRendererMaxPssKb` | {'int': 4511} |
| `chromeRendererPssKb` | {'int': 4511} |
| `chromeRenderers` | {'int': 4511} |
| `chromeTabs` | {'int': 4511} |
| `chromeTabsProbedProfiles` | {'int': 4511} |
| `chromeUtilityPssKb` | {'int': 4511} |
| `desktopPssKb` | {'int': 4511} |
| `hostPssKb` | {'int': 4511} |
| `kind` | {'str': 4511} |
| `memAvailableKb` | {'int': 4511} |
| `memTotalKb` | {'int': 4511} |
| `otherPssKb` | {'int': 4511} |
| `processes` | {'int': 4511} |
| `pssFallbackProcesses` | {'int': 4511} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4511} |
| `boundedLogPssKb` | {'int': 4511} |
| `boxNodeOtherPssKb` | {'int': 4511} |
| `cookiePersistPssKb` | {'int': 4511} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4511} |
| `execDaemonWindowProcesses` | {'int': 4511} |
| `execDaemonWindowPssKb` | {'int': 4511} |
| `kind` | {'str': 4511} |
| `playwrightServerPssKb` | {'int': 4511} |
| `playwrightWorkerPssKb` | {'int': 4511} |
| `sandHostPssKb` | {'int': 4511} |
| `sessionSyncPssKb` | {'int': 4511} |
| `supervisorPssKb` | {'int': 4511} |
| `uaGovernorPssKb` | {'int': 4511} |
| `unrecognizedNodeProcesses` | {'int': 4511} |
| `unrecognizedNodePssKb` | {'int': 4511} |
| `webBotAuthPssKb` | {'int': 4511} |
| `windowRouterPssKb` | {'int': 4511} |
| `xfcePanelPssKb` | {'int': 4511} |
| `xvfbPssKb` | {'int': 4511} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1024} |
| `kind` | {'str': 1024} |
| `source` | {'str': 1024} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4511 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
