# sandbox_telemetry_parse — 2026-12-22 23:44:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8003601 lines=17369
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7807 |
| `process_role_sample` | 7807 |
| `store_fuse_start` | 1743 |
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
| `chromeBrowserPssKb` | {'int': 7807} |
| `chromeGpuPssKb` | {'int': 7807} |
| `chromeOtherPssKb` | {'int': 7807} |
| `chromeProcesses` | {'int': 7807} |
| `chromeProfiles` | {'int': 7807} |
| `chromeRendererMaxPssKb` | {'int': 7807} |
| `chromeRendererPssKb` | {'int': 7807} |
| `chromeRenderers` | {'int': 7807} |
| `chromeTabs` | {'int': 7807} |
| `chromeTabsProbedProfiles` | {'int': 7807} |
| `chromeUtilityPssKb` | {'int': 7807} |
| `desktopPssKb` | {'int': 7807} |
| `hostPssKb` | {'int': 7807} |
| `kind` | {'str': 7807} |
| `memAvailableKb` | {'int': 7807} |
| `memTotalKb` | {'int': 7807} |
| `otherPssKb` | {'int': 7807} |
| `processes` | {'int': 7807} |
| `pssFallbackProcesses` | {'int': 7807} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7807} |
| `boundedLogPssKb` | {'int': 7807} |
| `boxNodeOtherPssKb` | {'int': 7807} |
| `cookiePersistPssKb` | {'int': 7807} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7807} |
| `execDaemonWindowProcesses` | {'int': 7807} |
| `execDaemonWindowPssKb` | {'int': 7807} |
| `kind` | {'str': 7807} |
| `playwrightServerPssKb` | {'int': 7807} |
| `playwrightWorkerPssKb` | {'int': 7807} |
| `sandHostPssKb` | {'int': 7807} |
| `sessionSyncPssKb` | {'int': 7807} |
| `supervisorPssKb` | {'int': 7807} |
| `uaGovernorPssKb` | {'int': 7807} |
| `unrecognizedNodeProcesses` | {'int': 7807} |
| `unrecognizedNodePssKb` | {'int': 7807} |
| `webBotAuthPssKb` | {'int': 7807} |
| `windowRouterPssKb` | {'int': 7807} |
| `xfcePanelPssKb` | {'int': 7807} |
| `xvfbPssKb` | {'int': 7807} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1743} |
| `kind` | {'str': 1743} |
| `source` | {'str': 1743} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7807 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
