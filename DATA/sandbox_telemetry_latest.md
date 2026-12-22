# sandbox_telemetry_parse — 2026-12-22 05:44:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7291812 lines=15810
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7116 |
| `process_role_sample` | 7116 |
| `store_fuse_start` | 1566 |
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
| `chromeBrowserPssKb` | {'int': 7116} |
| `chromeGpuPssKb` | {'int': 7116} |
| `chromeOtherPssKb` | {'int': 7116} |
| `chromeProcesses` | {'int': 7116} |
| `chromeProfiles` | {'int': 7116} |
| `chromeRendererMaxPssKb` | {'int': 7116} |
| `chromeRendererPssKb` | {'int': 7116} |
| `chromeRenderers` | {'int': 7116} |
| `chromeTabs` | {'int': 7116} |
| `chromeTabsProbedProfiles` | {'int': 7116} |
| `chromeUtilityPssKb` | {'int': 7116} |
| `desktopPssKb` | {'int': 7116} |
| `hostPssKb` | {'int': 7116} |
| `kind` | {'str': 7116} |
| `memAvailableKb` | {'int': 7116} |
| `memTotalKb` | {'int': 7116} |
| `otherPssKb` | {'int': 7116} |
| `processes` | {'int': 7116} |
| `pssFallbackProcesses` | {'int': 7116} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7116} |
| `boundedLogPssKb` | {'int': 7116} |
| `boxNodeOtherPssKb` | {'int': 7116} |
| `cookiePersistPssKb` | {'int': 7116} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7116} |
| `execDaemonWindowProcesses` | {'int': 7116} |
| `execDaemonWindowPssKb` | {'int': 7116} |
| `kind` | {'str': 7116} |
| `playwrightServerPssKb` | {'int': 7116} |
| `playwrightWorkerPssKb` | {'int': 7116} |
| `sandHostPssKb` | {'int': 7116} |
| `sessionSyncPssKb` | {'int': 7116} |
| `supervisorPssKb` | {'int': 7116} |
| `uaGovernorPssKb` | {'int': 7116} |
| `unrecognizedNodeProcesses` | {'int': 7116} |
| `unrecognizedNodePssKb` | {'int': 7116} |
| `webBotAuthPssKb` | {'int': 7116} |
| `windowRouterPssKb` | {'int': 7116} |
| `xfcePanelPssKb` | {'int': 7116} |
| `xvfbPssKb` | {'int': 7116} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1566} |
| `kind` | {'str': 1566} |
| `source` | {'str': 1566} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7116 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
