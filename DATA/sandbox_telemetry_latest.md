# sandbox_telemetry_parse — 2026-12-21 19:55:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6862965 lines=14884
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6696 |
| `process_role_sample` | 6696 |
| `store_fuse_start` | 1480 |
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
| `chromeBrowserPssKb` | {'int': 6696} |
| `chromeGpuPssKb` | {'int': 6696} |
| `chromeOtherPssKb` | {'int': 6696} |
| `chromeProcesses` | {'int': 6696} |
| `chromeProfiles` | {'int': 6696} |
| `chromeRendererMaxPssKb` | {'int': 6696} |
| `chromeRendererPssKb` | {'int': 6696} |
| `chromeRenderers` | {'int': 6696} |
| `chromeTabs` | {'int': 6696} |
| `chromeTabsProbedProfiles` | {'int': 6696} |
| `chromeUtilityPssKb` | {'int': 6696} |
| `desktopPssKb` | {'int': 6696} |
| `hostPssKb` | {'int': 6696} |
| `kind` | {'str': 6696} |
| `memAvailableKb` | {'int': 6696} |
| `memTotalKb` | {'int': 6696} |
| `otherPssKb` | {'int': 6696} |
| `processes` | {'int': 6696} |
| `pssFallbackProcesses` | {'int': 6696} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6696} |
| `boundedLogPssKb` | {'int': 6696} |
| `boxNodeOtherPssKb` | {'int': 6696} |
| `cookiePersistPssKb` | {'int': 6696} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6696} |
| `execDaemonWindowProcesses` | {'int': 6696} |
| `execDaemonWindowPssKb` | {'int': 6696} |
| `kind` | {'str': 6696} |
| `playwrightServerPssKb` | {'int': 6696} |
| `playwrightWorkerPssKb` | {'int': 6696} |
| `sandHostPssKb` | {'int': 6696} |
| `sessionSyncPssKb` | {'int': 6696} |
| `supervisorPssKb` | {'int': 6696} |
| `uaGovernorPssKb` | {'int': 6696} |
| `unrecognizedNodeProcesses` | {'int': 6696} |
| `unrecognizedNodePssKb` | {'int': 6696} |
| `webBotAuthPssKb` | {'int': 6696} |
| `windowRouterPssKb` | {'int': 6696} |
| `xfcePanelPssKb` | {'int': 6696} |
| `xvfbPssKb` | {'int': 6696} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1480} |
| `kind` | {'str': 1480} |
| `source` | {'str': 1480} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6696 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
