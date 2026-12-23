# sandbox_telemetry_parse — 2026-12-23 06:16:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8291511 lines=17981
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8088 |
| `process_role_sample` | 8088 |
| `store_fuse_start` | 1793 |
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
| `chromeBrowserPssKb` | {'int': 8088} |
| `chromeGpuPssKb` | {'int': 8088} |
| `chromeOtherPssKb` | {'int': 8088} |
| `chromeProcesses` | {'int': 8088} |
| `chromeProfiles` | {'int': 8088} |
| `chromeRendererMaxPssKb` | {'int': 8088} |
| `chromeRendererPssKb` | {'int': 8088} |
| `chromeRenderers` | {'int': 8088} |
| `chromeTabs` | {'int': 8088} |
| `chromeTabsProbedProfiles` | {'int': 8088} |
| `chromeUtilityPssKb` | {'int': 8088} |
| `desktopPssKb` | {'int': 8088} |
| `hostPssKb` | {'int': 8088} |
| `kind` | {'str': 8088} |
| `memAvailableKb` | {'int': 8088} |
| `memTotalKb` | {'int': 8088} |
| `otherPssKb` | {'int': 8088} |
| `processes` | {'int': 8088} |
| `pssFallbackProcesses` | {'int': 8088} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 8088} |
| `boundedLogPssKb` | {'int': 8088} |
| `boxNodeOtherPssKb` | {'int': 8088} |
| `cookiePersistPssKb` | {'int': 8088} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 8088} |
| `execDaemonWindowProcesses` | {'int': 8088} |
| `execDaemonWindowPssKb` | {'int': 8088} |
| `kind` | {'str': 8088} |
| `playwrightServerPssKb` | {'int': 8088} |
| `playwrightWorkerPssKb` | {'int': 8088} |
| `sandHostPssKb` | {'int': 8088} |
| `sessionSyncPssKb` | {'int': 8088} |
| `supervisorPssKb` | {'int': 8088} |
| `uaGovernorPssKb` | {'int': 8088} |
| `unrecognizedNodeProcesses` | {'int': 8088} |
| `unrecognizedNodePssKb` | {'int': 8088} |
| `webBotAuthPssKb` | {'int': 8088} |
| `windowRouterPssKb` | {'int': 8088} |
| `xfcePanelPssKb` | {'int': 8088} |
| `xvfbPssKb` | {'int': 8088} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1793} |
| `kind` | {'str': 1793} |
| `source` | {'str': 1793} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=8088 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
