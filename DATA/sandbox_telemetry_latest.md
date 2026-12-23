# sandbox_telemetry_parse — 2026-12-23 06:44:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8309937 lines=18020
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8106 |
| `process_role_sample` | 8106 |
| `store_fuse_start` | 1796 |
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
| `chromeBrowserPssKb` | {'int': 8106} |
| `chromeGpuPssKb` | {'int': 8106} |
| `chromeOtherPssKb` | {'int': 8106} |
| `chromeProcesses` | {'int': 8106} |
| `chromeProfiles` | {'int': 8106} |
| `chromeRendererMaxPssKb` | {'int': 8106} |
| `chromeRendererPssKb` | {'int': 8106} |
| `chromeRenderers` | {'int': 8106} |
| `chromeTabs` | {'int': 8106} |
| `chromeTabsProbedProfiles` | {'int': 8106} |
| `chromeUtilityPssKb` | {'int': 8106} |
| `desktopPssKb` | {'int': 8106} |
| `hostPssKb` | {'int': 8106} |
| `kind` | {'str': 8106} |
| `memAvailableKb` | {'int': 8106} |
| `memTotalKb` | {'int': 8106} |
| `otherPssKb` | {'int': 8106} |
| `processes` | {'int': 8106} |
| `pssFallbackProcesses` | {'int': 8106} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 8106} |
| `boundedLogPssKb` | {'int': 8106} |
| `boxNodeOtherPssKb` | {'int': 8106} |
| `cookiePersistPssKb` | {'int': 8106} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 8106} |
| `execDaemonWindowProcesses` | {'int': 8106} |
| `execDaemonWindowPssKb` | {'int': 8106} |
| `kind` | {'str': 8106} |
| `playwrightServerPssKb` | {'int': 8106} |
| `playwrightWorkerPssKb` | {'int': 8106} |
| `sandHostPssKb` | {'int': 8106} |
| `sessionSyncPssKb` | {'int': 8106} |
| `supervisorPssKb` | {'int': 8106} |
| `uaGovernorPssKb` | {'int': 8106} |
| `unrecognizedNodeProcesses` | {'int': 8106} |
| `unrecognizedNodePssKb` | {'int': 8106} |
| `webBotAuthPssKb` | {'int': 8106} |
| `windowRouterPssKb` | {'int': 8106} |
| `xfcePanelPssKb` | {'int': 8106} |
| `xvfbPssKb` | {'int': 8106} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1796} |
| `kind` | {'str': 1796} |
| `source` | {'str': 1796} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=8106 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
