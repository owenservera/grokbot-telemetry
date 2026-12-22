# sandbox_telemetry_parse — 2026-12-22 04:31:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7234816 lines=15689
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7060 |
| `process_role_sample` | 7060 |
| `store_fuse_start` | 1557 |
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
| `chromeBrowserPssKb` | {'int': 7060} |
| `chromeGpuPssKb` | {'int': 7060} |
| `chromeOtherPssKb` | {'int': 7060} |
| `chromeProcesses` | {'int': 7060} |
| `chromeProfiles` | {'int': 7060} |
| `chromeRendererMaxPssKb` | {'int': 7060} |
| `chromeRendererPssKb` | {'int': 7060} |
| `chromeRenderers` | {'int': 7060} |
| `chromeTabs` | {'int': 7060} |
| `chromeTabsProbedProfiles` | {'int': 7060} |
| `chromeUtilityPssKb` | {'int': 7060} |
| `desktopPssKb` | {'int': 7060} |
| `hostPssKb` | {'int': 7060} |
| `kind` | {'str': 7060} |
| `memAvailableKb` | {'int': 7060} |
| `memTotalKb` | {'int': 7060} |
| `otherPssKb` | {'int': 7060} |
| `processes` | {'int': 7060} |
| `pssFallbackProcesses` | {'int': 7060} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7060} |
| `boundedLogPssKb` | {'int': 7060} |
| `boxNodeOtherPssKb` | {'int': 7060} |
| `cookiePersistPssKb` | {'int': 7060} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7060} |
| `execDaemonWindowProcesses` | {'int': 7060} |
| `execDaemonWindowPssKb` | {'int': 7060} |
| `kind` | {'str': 7060} |
| `playwrightServerPssKb` | {'int': 7060} |
| `playwrightWorkerPssKb` | {'int': 7060} |
| `sandHostPssKb` | {'int': 7060} |
| `sessionSyncPssKb` | {'int': 7060} |
| `supervisorPssKb` | {'int': 7060} |
| `uaGovernorPssKb` | {'int': 7060} |
| `unrecognizedNodeProcesses` | {'int': 7060} |
| `unrecognizedNodePssKb` | {'int': 7060} |
| `webBotAuthPssKb` | {'int': 7060} |
| `windowRouterPssKb` | {'int': 7060} |
| `xfcePanelPssKb` | {'int': 7060} |
| `xvfbPssKb` | {'int': 7060} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1557} |
| `kind` | {'str': 1557} |
| `source` | {'str': 1557} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7060 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
