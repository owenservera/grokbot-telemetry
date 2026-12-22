# sandbox_telemetry_parse — 2026-12-22 03:02:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7172348 lines=15552
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6999 |
| `process_role_sample` | 6999 |
| `store_fuse_start` | 1542 |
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
| `chromeBrowserPssKb` | {'int': 6999} |
| `chromeGpuPssKb` | {'int': 6999} |
| `chromeOtherPssKb` | {'int': 6999} |
| `chromeProcesses` | {'int': 6999} |
| `chromeProfiles` | {'int': 6999} |
| `chromeRendererMaxPssKb` | {'int': 6999} |
| `chromeRendererPssKb` | {'int': 6999} |
| `chromeRenderers` | {'int': 6999} |
| `chromeTabs` | {'int': 6999} |
| `chromeTabsProbedProfiles` | {'int': 6999} |
| `chromeUtilityPssKb` | {'int': 6999} |
| `desktopPssKb` | {'int': 6999} |
| `hostPssKb` | {'int': 6999} |
| `kind` | {'str': 6999} |
| `memAvailableKb` | {'int': 6999} |
| `memTotalKb` | {'int': 6999} |
| `otherPssKb` | {'int': 6999} |
| `processes` | {'int': 6999} |
| `pssFallbackProcesses` | {'int': 6999} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6999} |
| `boundedLogPssKb` | {'int': 6999} |
| `boxNodeOtherPssKb` | {'int': 6999} |
| `cookiePersistPssKb` | {'int': 6999} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6999} |
| `execDaemonWindowProcesses` | {'int': 6999} |
| `execDaemonWindowPssKb` | {'int': 6999} |
| `kind` | {'str': 6999} |
| `playwrightServerPssKb` | {'int': 6999} |
| `playwrightWorkerPssKb` | {'int': 6999} |
| `sandHostPssKb` | {'int': 6999} |
| `sessionSyncPssKb` | {'int': 6999} |
| `supervisorPssKb` | {'int': 6999} |
| `uaGovernorPssKb` | {'int': 6999} |
| `unrecognizedNodeProcesses` | {'int': 6999} |
| `unrecognizedNodePssKb` | {'int': 6999} |
| `webBotAuthPssKb` | {'int': 6999} |
| `windowRouterPssKb` | {'int': 6999} |
| `xfcePanelPssKb` | {'int': 6999} |
| `xvfbPssKb` | {'int': 6999} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1542} |
| `kind` | {'str': 1542} |
| `source` | {'str': 1542} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6999 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
