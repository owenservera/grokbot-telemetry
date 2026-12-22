# sandbox_telemetry_parse — 2026-12-22 07:14:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7349504 lines=15939
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7172 |
| `process_role_sample` | 7172 |
| `store_fuse_start` | 1583 |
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
| `chromeBrowserPssKb` | {'int': 7172} |
| `chromeGpuPssKb` | {'int': 7172} |
| `chromeOtherPssKb` | {'int': 7172} |
| `chromeProcesses` | {'int': 7172} |
| `chromeProfiles` | {'int': 7172} |
| `chromeRendererMaxPssKb` | {'int': 7172} |
| `chromeRendererPssKb` | {'int': 7172} |
| `chromeRenderers` | {'int': 7172} |
| `chromeTabs` | {'int': 7172} |
| `chromeTabsProbedProfiles` | {'int': 7172} |
| `chromeUtilityPssKb` | {'int': 7172} |
| `desktopPssKb` | {'int': 7172} |
| `hostPssKb` | {'int': 7172} |
| `kind` | {'str': 7172} |
| `memAvailableKb` | {'int': 7172} |
| `memTotalKb` | {'int': 7172} |
| `otherPssKb` | {'int': 7172} |
| `processes` | {'int': 7172} |
| `pssFallbackProcesses` | {'int': 7172} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7172} |
| `boundedLogPssKb` | {'int': 7172} |
| `boxNodeOtherPssKb` | {'int': 7172} |
| `cookiePersistPssKb` | {'int': 7172} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7172} |
| `execDaemonWindowProcesses` | {'int': 7172} |
| `execDaemonWindowPssKb` | {'int': 7172} |
| `kind` | {'str': 7172} |
| `playwrightServerPssKb` | {'int': 7172} |
| `playwrightWorkerPssKb` | {'int': 7172} |
| `sandHostPssKb` | {'int': 7172} |
| `sessionSyncPssKb` | {'int': 7172} |
| `supervisorPssKb` | {'int': 7172} |
| `uaGovernorPssKb` | {'int': 7172} |
| `unrecognizedNodeProcesses` | {'int': 7172} |
| `unrecognizedNodePssKb` | {'int': 7172} |
| `webBotAuthPssKb` | {'int': 7172} |
| `windowRouterPssKb` | {'int': 7172} |
| `xfcePanelPssKb` | {'int': 7172} |
| `xvfbPssKb` | {'int': 7172} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1583} |
| `kind` | {'str': 1583} |
| `source` | {'str': 1583} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7172 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
