# sandbox_telemetry_parse — 2026-12-22 03:50:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7206060 lines=15625
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7032 |
| `process_role_sample` | 7032 |
| `store_fuse_start` | 1549 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 7032} |
| `chromeGpuPssKb` | {'int': 7032} |
| `chromeOtherPssKb` | {'int': 7032} |
| `chromeProcesses` | {'int': 7032} |
| `chromeProfiles` | {'int': 7032} |
| `chromeRendererMaxPssKb` | {'int': 7032} |
| `chromeRendererPssKb` | {'int': 7032} |
| `chromeRenderers` | {'int': 7032} |
| `chromeTabs` | {'int': 7032} |
| `chromeTabsProbedProfiles` | {'int': 7032} |
| `chromeUtilityPssKb` | {'int': 7032} |
| `desktopPssKb` | {'int': 7032} |
| `hostPssKb` | {'int': 7032} |
| `kind` | {'str': 7032} |
| `memAvailableKb` | {'int': 7032} |
| `memTotalKb` | {'int': 7032} |
| `otherPssKb` | {'int': 7032} |
| `processes` | {'int': 7032} |
| `pssFallbackProcesses` | {'int': 7032} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7032} |
| `boundedLogPssKb` | {'int': 7032} |
| `boxNodeOtherPssKb` | {'int': 7032} |
| `cookiePersistPssKb` | {'int': 7032} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7032} |
| `execDaemonWindowProcesses` | {'int': 7032} |
| `execDaemonWindowPssKb` | {'int': 7032} |
| `kind` | {'str': 7032} |
| `playwrightServerPssKb` | {'int': 7032} |
| `playwrightWorkerPssKb` | {'int': 7032} |
| `sandHostPssKb` | {'int': 7032} |
| `sessionSyncPssKb` | {'int': 7032} |
| `supervisorPssKb` | {'int': 7032} |
| `uaGovernorPssKb` | {'int': 7032} |
| `unrecognizedNodeProcesses` | {'int': 7032} |
| `unrecognizedNodePssKb` | {'int': 7032} |
| `webBotAuthPssKb` | {'int': 7032} |
| `windowRouterPssKb` | {'int': 7032} |
| `xfcePanelPssKb` | {'int': 7032} |
| `xvfbPssKb` | {'int': 7032} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1549} |
| `kind` | {'str': 1549} |
| `source` | {'str': 1549} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7032 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
