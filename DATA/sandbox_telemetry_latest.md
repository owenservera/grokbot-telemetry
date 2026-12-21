# sandbox_telemetry_parse — 2026-12-21 19:12:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6830406 lines=14815
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6664 |
| `process_role_sample` | 6664 |
| `store_fuse_start` | 1475 |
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
| `chromeBrowserPssKb` | {'int': 6664} |
| `chromeGpuPssKb` | {'int': 6664} |
| `chromeOtherPssKb` | {'int': 6664} |
| `chromeProcesses` | {'int': 6664} |
| `chromeProfiles` | {'int': 6664} |
| `chromeRendererMaxPssKb` | {'int': 6664} |
| `chromeRendererPssKb` | {'int': 6664} |
| `chromeRenderers` | {'int': 6664} |
| `chromeTabs` | {'int': 6664} |
| `chromeTabsProbedProfiles` | {'int': 6664} |
| `chromeUtilityPssKb` | {'int': 6664} |
| `desktopPssKb` | {'int': 6664} |
| `hostPssKb` | {'int': 6664} |
| `kind` | {'str': 6664} |
| `memAvailableKb` | {'int': 6664} |
| `memTotalKb` | {'int': 6664} |
| `otherPssKb` | {'int': 6664} |
| `processes` | {'int': 6664} |
| `pssFallbackProcesses` | {'int': 6664} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6664} |
| `boundedLogPssKb` | {'int': 6664} |
| `boxNodeOtherPssKb` | {'int': 6664} |
| `cookiePersistPssKb` | {'int': 6664} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6664} |
| `execDaemonWindowProcesses` | {'int': 6664} |
| `execDaemonWindowPssKb` | {'int': 6664} |
| `kind` | {'str': 6664} |
| `playwrightServerPssKb` | {'int': 6664} |
| `playwrightWorkerPssKb` | {'int': 6664} |
| `sandHostPssKb` | {'int': 6664} |
| `sessionSyncPssKb` | {'int': 6664} |
| `supervisorPssKb` | {'int': 6664} |
| `uaGovernorPssKb` | {'int': 6664} |
| `unrecognizedNodeProcesses` | {'int': 6664} |
| `unrecognizedNodePssKb` | {'int': 6664} |
| `webBotAuthPssKb` | {'int': 6664} |
| `windowRouterPssKb` | {'int': 6664} |
| `xfcePanelPssKb` | {'int': 6664} |
| `xvfbPssKb` | {'int': 6664} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1475} |
| `kind` | {'str': 1475} |
| `source` | {'str': 1475} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6664 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
