# sandbox_telemetry_parse — 2026-12-23 07:36:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8359803 lines=18122
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8155 |
| `process_role_sample` | 8155 |
| `store_fuse_start` | 1800 |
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
| `chromeBrowserPssKb` | {'int': 8155} |
| `chromeGpuPssKb` | {'int': 8155} |
| `chromeOtherPssKb` | {'int': 8155} |
| `chromeProcesses` | {'int': 8155} |
| `chromeProfiles` | {'int': 8155} |
| `chromeRendererMaxPssKb` | {'int': 8155} |
| `chromeRendererPssKb` | {'int': 8155} |
| `chromeRenderers` | {'int': 8155} |
| `chromeTabs` | {'int': 8155} |
| `chromeTabsProbedProfiles` | {'int': 8155} |
| `chromeUtilityPssKb` | {'int': 8155} |
| `desktopPssKb` | {'int': 8155} |
| `hostPssKb` | {'int': 8155} |
| `kind` | {'str': 8155} |
| `memAvailableKb` | {'int': 8155} |
| `memTotalKb` | {'int': 8155} |
| `otherPssKb` | {'int': 8155} |
| `processes` | {'int': 8155} |
| `pssFallbackProcesses` | {'int': 8155} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 8155} |
| `boundedLogPssKb` | {'int': 8155} |
| `boxNodeOtherPssKb` | {'int': 8155} |
| `cookiePersistPssKb` | {'int': 8155} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 8155} |
| `execDaemonWindowProcesses` | {'int': 8155} |
| `execDaemonWindowPssKb` | {'int': 8155} |
| `kind` | {'str': 8155} |
| `playwrightServerPssKb` | {'int': 8155} |
| `playwrightWorkerPssKb` | {'int': 8155} |
| `sandHostPssKb` | {'int': 8155} |
| `sessionSyncPssKb` | {'int': 8155} |
| `supervisorPssKb` | {'int': 8155} |
| `uaGovernorPssKb` | {'int': 8155} |
| `unrecognizedNodeProcesses` | {'int': 8155} |
| `unrecognizedNodePssKb` | {'int': 8155} |
| `webBotAuthPssKb` | {'int': 8155} |
| `windowRouterPssKb` | {'int': 8155} |
| `xfcePanelPssKb` | {'int': 8155} |
| `xvfbPssKb` | {'int': 8155} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1800} |
| `kind` | {'str': 1800} |
| `source` | {'str': 1800} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=8155 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
