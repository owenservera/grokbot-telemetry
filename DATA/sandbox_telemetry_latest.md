# sandbox_telemetry_parse — 2026-12-16 23:50:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4150629 lines=9035
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4047 |
| `process_role_sample` | 4047 |
| `store_fuse_start` | 931 |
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
| `chromeBrowserPssKb` | {'int': 4047} |
| `chromeGpuPssKb` | {'int': 4047} |
| `chromeOtherPssKb` | {'int': 4047} |
| `chromeProcesses` | {'int': 4047} |
| `chromeProfiles` | {'int': 4047} |
| `chromeRendererMaxPssKb` | {'int': 4047} |
| `chromeRendererPssKb` | {'int': 4047} |
| `chromeRenderers` | {'int': 4047} |
| `chromeTabs` | {'int': 4047} |
| `chromeTabsProbedProfiles` | {'int': 4047} |
| `chromeUtilityPssKb` | {'int': 4047} |
| `desktopPssKb` | {'int': 4047} |
| `hostPssKb` | {'int': 4047} |
| `kind` | {'str': 4047} |
| `memAvailableKb` | {'int': 4047} |
| `memTotalKb` | {'int': 4047} |
| `otherPssKb` | {'int': 4047} |
| `processes` | {'int': 4047} |
| `pssFallbackProcesses` | {'int': 4047} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4047} |
| `boundedLogPssKb` | {'int': 4047} |
| `boxNodeOtherPssKb` | {'int': 4047} |
| `cookiePersistPssKb` | {'int': 4047} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4047} |
| `execDaemonWindowProcesses` | {'int': 4047} |
| `execDaemonWindowPssKb` | {'int': 4047} |
| `kind` | {'str': 4047} |
| `playwrightServerPssKb` | {'int': 4047} |
| `playwrightWorkerPssKb` | {'int': 4047} |
| `sandHostPssKb` | {'int': 4047} |
| `sessionSyncPssKb` | {'int': 4047} |
| `supervisorPssKb` | {'int': 4047} |
| `uaGovernorPssKb` | {'int': 4047} |
| `unrecognizedNodeProcesses` | {'int': 4047} |
| `unrecognizedNodePssKb` | {'int': 4047} |
| `webBotAuthPssKb` | {'int': 4047} |
| `windowRouterPssKb` | {'int': 4047} |
| `xfcePanelPssKb` | {'int': 4047} |
| `xvfbPssKb` | {'int': 4047} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 931} |
| `kind` | {'str': 931} |
| `source` | {'str': 931} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4047 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
