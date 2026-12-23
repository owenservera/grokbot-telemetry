# sandbox_telemetry_parse — 2026-12-23 05:55:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8270132 lines=17937
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8067 |
| `process_role_sample` | 8067 |
| `store_fuse_start` | 1791 |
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
| `chromeBrowserPssKb` | {'int': 8067} |
| `chromeGpuPssKb` | {'int': 8067} |
| `chromeOtherPssKb` | {'int': 8067} |
| `chromeProcesses` | {'int': 8067} |
| `chromeProfiles` | {'int': 8067} |
| `chromeRendererMaxPssKb` | {'int': 8067} |
| `chromeRendererPssKb` | {'int': 8067} |
| `chromeRenderers` | {'int': 8067} |
| `chromeTabs` | {'int': 8067} |
| `chromeTabsProbedProfiles` | {'int': 8067} |
| `chromeUtilityPssKb` | {'int': 8067} |
| `desktopPssKb` | {'int': 8067} |
| `hostPssKb` | {'int': 8067} |
| `kind` | {'str': 8067} |
| `memAvailableKb` | {'int': 8067} |
| `memTotalKb` | {'int': 8067} |
| `otherPssKb` | {'int': 8067} |
| `processes` | {'int': 8067} |
| `pssFallbackProcesses` | {'int': 8067} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 8067} |
| `boundedLogPssKb` | {'int': 8067} |
| `boxNodeOtherPssKb` | {'int': 8067} |
| `cookiePersistPssKb` | {'int': 8067} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 8067} |
| `execDaemonWindowProcesses` | {'int': 8067} |
| `execDaemonWindowPssKb` | {'int': 8067} |
| `kind` | {'str': 8067} |
| `playwrightServerPssKb` | {'int': 8067} |
| `playwrightWorkerPssKb` | {'int': 8067} |
| `sandHostPssKb` | {'int': 8067} |
| `sessionSyncPssKb` | {'int': 8067} |
| `supervisorPssKb` | {'int': 8067} |
| `uaGovernorPssKb` | {'int': 8067} |
| `unrecognizedNodeProcesses` | {'int': 8067} |
| `unrecognizedNodePssKb` | {'int': 8067} |
| `webBotAuthPssKb` | {'int': 8067} |
| `windowRouterPssKb` | {'int': 8067} |
| `xfcePanelPssKb` | {'int': 8067} |
| `xvfbPssKb` | {'int': 8067} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1791} |
| `kind` | {'str': 1791} |
| `source` | {'str': 1791} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=8067 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
