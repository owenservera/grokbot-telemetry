# sandbox_telemetry_parse — 2026-12-22 20:06:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7863148 lines=17058
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7671 |
| `process_role_sample` | 7671 |
| `store_fuse_start` | 1704 |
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
| `chromeBrowserPssKb` | {'int': 7671} |
| `chromeGpuPssKb` | {'int': 7671} |
| `chromeOtherPssKb` | {'int': 7671} |
| `chromeProcesses` | {'int': 7671} |
| `chromeProfiles` | {'int': 7671} |
| `chromeRendererMaxPssKb` | {'int': 7671} |
| `chromeRendererPssKb` | {'int': 7671} |
| `chromeRenderers` | {'int': 7671} |
| `chromeTabs` | {'int': 7671} |
| `chromeTabsProbedProfiles` | {'int': 7671} |
| `chromeUtilityPssKb` | {'int': 7671} |
| `desktopPssKb` | {'int': 7671} |
| `hostPssKb` | {'int': 7671} |
| `kind` | {'str': 7671} |
| `memAvailableKb` | {'int': 7671} |
| `memTotalKb` | {'int': 7671} |
| `otherPssKb` | {'int': 7671} |
| `processes` | {'int': 7671} |
| `pssFallbackProcesses` | {'int': 7671} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7671} |
| `boundedLogPssKb` | {'int': 7671} |
| `boxNodeOtherPssKb` | {'int': 7671} |
| `cookiePersistPssKb` | {'int': 7671} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7671} |
| `execDaemonWindowProcesses` | {'int': 7671} |
| `execDaemonWindowPssKb` | {'int': 7671} |
| `kind` | {'str': 7671} |
| `playwrightServerPssKb` | {'int': 7671} |
| `playwrightWorkerPssKb` | {'int': 7671} |
| `sandHostPssKb` | {'int': 7671} |
| `sessionSyncPssKb` | {'int': 7671} |
| `supervisorPssKb` | {'int': 7671} |
| `uaGovernorPssKb` | {'int': 7671} |
| `unrecognizedNodeProcesses` | {'int': 7671} |
| `unrecognizedNodePssKb` | {'int': 7671} |
| `webBotAuthPssKb` | {'int': 7671} |
| `windowRouterPssKb` | {'int': 7671} |
| `xfcePanelPssKb` | {'int': 7671} |
| `xvfbPssKb` | {'int': 7671} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1704} |
| `kind` | {'str': 1704} |
| `source` | {'str': 1704} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7671 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
