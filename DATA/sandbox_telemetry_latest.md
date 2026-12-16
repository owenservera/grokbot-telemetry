# sandbox_telemetry_parse — 2026-12-16 07:34:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3405943 lines=7455
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3320 |
| `process_role_sample` | 3320 |
| `store_fuse_start` | 805 |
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
| `chromeBrowserPssKb` | {'int': 3320} |
| `chromeGpuPssKb` | {'int': 3320} |
| `chromeOtherPssKb` | {'int': 3320} |
| `chromeProcesses` | {'int': 3320} |
| `chromeProfiles` | {'int': 3320} |
| `chromeRendererMaxPssKb` | {'int': 3320} |
| `chromeRendererPssKb` | {'int': 3320} |
| `chromeRenderers` | {'int': 3320} |
| `chromeTabs` | {'int': 3320} |
| `chromeTabsProbedProfiles` | {'int': 3320} |
| `chromeUtilityPssKb` | {'int': 3320} |
| `desktopPssKb` | {'int': 3320} |
| `hostPssKb` | {'int': 3320} |
| `kind` | {'str': 3320} |
| `memAvailableKb` | {'int': 3320} |
| `memTotalKb` | {'int': 3320} |
| `otherPssKb` | {'int': 3320} |
| `processes` | {'int': 3320} |
| `pssFallbackProcesses` | {'int': 3320} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3320} |
| `boundedLogPssKb` | {'int': 3320} |
| `boxNodeOtherPssKb` | {'int': 3320} |
| `cookiePersistPssKb` | {'int': 3320} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3320} |
| `execDaemonWindowProcesses` | {'int': 3320} |
| `execDaemonWindowPssKb` | {'int': 3320} |
| `kind` | {'str': 3320} |
| `playwrightServerPssKb` | {'int': 3320} |
| `playwrightWorkerPssKb` | {'int': 3320} |
| `sandHostPssKb` | {'int': 3320} |
| `sessionSyncPssKb` | {'int': 3320} |
| `supervisorPssKb` | {'int': 3320} |
| `uaGovernorPssKb` | {'int': 3320} |
| `unrecognizedNodeProcesses` | {'int': 3320} |
| `unrecognizedNodePssKb` | {'int': 3320} |
| `webBotAuthPssKb` | {'int': 3320} |
| `windowRouterPssKb` | {'int': 3320} |
| `xfcePanelPssKb` | {'int': 3320} |
| `xvfbPssKb` | {'int': 3320} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 805} |
| `kind` | {'str': 805} |
| `source` | {'str': 805} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3320 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
