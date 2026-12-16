# sandbox_telemetry_parse — 2026-12-16 07:45:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3417075 lines=7477
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3331 |
| `process_role_sample` | 3331 |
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
| `chromeBrowserPssKb` | {'int': 3331} |
| `chromeGpuPssKb` | {'int': 3331} |
| `chromeOtherPssKb` | {'int': 3331} |
| `chromeProcesses` | {'int': 3331} |
| `chromeProfiles` | {'int': 3331} |
| `chromeRendererMaxPssKb` | {'int': 3331} |
| `chromeRendererPssKb` | {'int': 3331} |
| `chromeRenderers` | {'int': 3331} |
| `chromeTabs` | {'int': 3331} |
| `chromeTabsProbedProfiles` | {'int': 3331} |
| `chromeUtilityPssKb` | {'int': 3331} |
| `desktopPssKb` | {'int': 3331} |
| `hostPssKb` | {'int': 3331} |
| `kind` | {'str': 3331} |
| `memAvailableKb` | {'int': 3331} |
| `memTotalKb` | {'int': 3331} |
| `otherPssKb` | {'int': 3331} |
| `processes` | {'int': 3331} |
| `pssFallbackProcesses` | {'int': 3331} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3331} |
| `boundedLogPssKb` | {'int': 3331} |
| `boxNodeOtherPssKb` | {'int': 3331} |
| `cookiePersistPssKb` | {'int': 3331} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3331} |
| `execDaemonWindowProcesses` | {'int': 3331} |
| `execDaemonWindowPssKb` | {'int': 3331} |
| `kind` | {'str': 3331} |
| `playwrightServerPssKb` | {'int': 3331} |
| `playwrightWorkerPssKb` | {'int': 3331} |
| `sandHostPssKb` | {'int': 3331} |
| `sessionSyncPssKb` | {'int': 3331} |
| `supervisorPssKb` | {'int': 3331} |
| `uaGovernorPssKb` | {'int': 3331} |
| `unrecognizedNodeProcesses` | {'int': 3331} |
| `unrecognizedNodePssKb` | {'int': 3331} |
| `webBotAuthPssKb` | {'int': 3331} |
| `windowRouterPssKb` | {'int': 3331} |
| `xfcePanelPssKb` | {'int': 3331} |
| `xvfbPssKb` | {'int': 3331} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 805} |
| `kind` | {'str': 805} |
| `source` | {'str': 805} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3331 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
