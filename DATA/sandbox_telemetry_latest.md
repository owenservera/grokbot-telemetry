# sandbox_telemetry_parse — 2026-12-23 02:26:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8114673 lines=17610
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7915 |
| `process_role_sample` | 7915 |
| `store_fuse_start` | 1768 |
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
| `chromeBrowserPssKb` | {'int': 7915} |
| `chromeGpuPssKb` | {'int': 7915} |
| `chromeOtherPssKb` | {'int': 7915} |
| `chromeProcesses` | {'int': 7915} |
| `chromeProfiles` | {'int': 7915} |
| `chromeRendererMaxPssKb` | {'int': 7915} |
| `chromeRendererPssKb` | {'int': 7915} |
| `chromeRenderers` | {'int': 7915} |
| `chromeTabs` | {'int': 7915} |
| `chromeTabsProbedProfiles` | {'int': 7915} |
| `chromeUtilityPssKb` | {'int': 7915} |
| `desktopPssKb` | {'int': 7915} |
| `hostPssKb` | {'int': 7915} |
| `kind` | {'str': 7915} |
| `memAvailableKb` | {'int': 7915} |
| `memTotalKb` | {'int': 7915} |
| `otherPssKb` | {'int': 7915} |
| `processes` | {'int': 7915} |
| `pssFallbackProcesses` | {'int': 7915} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7915} |
| `boundedLogPssKb` | {'int': 7915} |
| `boxNodeOtherPssKb` | {'int': 7915} |
| `cookiePersistPssKb` | {'int': 7915} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7915} |
| `execDaemonWindowProcesses` | {'int': 7915} |
| `execDaemonWindowPssKb` | {'int': 7915} |
| `kind` | {'str': 7915} |
| `playwrightServerPssKb` | {'int': 7915} |
| `playwrightWorkerPssKb` | {'int': 7915} |
| `sandHostPssKb` | {'int': 7915} |
| `sessionSyncPssKb` | {'int': 7915} |
| `supervisorPssKb` | {'int': 7915} |
| `uaGovernorPssKb` | {'int': 7915} |
| `unrecognizedNodeProcesses` | {'int': 7915} |
| `unrecognizedNodePssKb` | {'int': 7915} |
| `webBotAuthPssKb` | {'int': 7915} |
| `windowRouterPssKb` | {'int': 7915} |
| `xfcePanelPssKb` | {'int': 7915} |
| `xvfbPssKb` | {'int': 7915} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1768} |
| `kind` | {'str': 1768} |
| `source` | {'str': 1768} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7915 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
