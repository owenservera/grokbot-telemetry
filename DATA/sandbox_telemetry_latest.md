# sandbox_telemetry_parse — 2026-12-18 19:23:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6074266 lines=13184
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5924 |
| `process_role_sample` | 5924 |
| `store_fuse_start` | 1326 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 5924} |
| `chromeGpuPssKb` | {'int': 5924} |
| `chromeOtherPssKb` | {'int': 5924} |
| `chromeProcesses` | {'int': 5924} |
| `chromeProfiles` | {'int': 5924} |
| `chromeRendererMaxPssKb` | {'int': 5924} |
| `chromeRendererPssKb` | {'int': 5924} |
| `chromeRenderers` | {'int': 5924} |
| `chromeTabs` | {'int': 5924} |
| `chromeTabsProbedProfiles` | {'int': 5924} |
| `chromeUtilityPssKb` | {'int': 5924} |
| `desktopPssKb` | {'int': 5924} |
| `hostPssKb` | {'int': 5924} |
| `kind` | {'str': 5924} |
| `memAvailableKb` | {'int': 5924} |
| `memTotalKb` | {'int': 5924} |
| `otherPssKb` | {'int': 5924} |
| `processes` | {'int': 5924} |
| `pssFallbackProcesses` | {'int': 5924} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5924} |
| `boundedLogPssKb` | {'int': 5924} |
| `boxNodeOtherPssKb` | {'int': 5924} |
| `cookiePersistPssKb` | {'int': 5924} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5924} |
| `execDaemonWindowProcesses` | {'int': 5924} |
| `execDaemonWindowPssKb` | {'int': 5924} |
| `kind` | {'str': 5924} |
| `playwrightServerPssKb` | {'int': 5924} |
| `playwrightWorkerPssKb` | {'int': 5924} |
| `sandHostPssKb` | {'int': 5924} |
| `sessionSyncPssKb` | {'int': 5924} |
| `supervisorPssKb` | {'int': 5924} |
| `uaGovernorPssKb` | {'int': 5924} |
| `unrecognizedNodeProcesses` | {'int': 5924} |
| `unrecognizedNodePssKb` | {'int': 5924} |
| `webBotAuthPssKb` | {'int': 5924} |
| `windowRouterPssKb` | {'int': 5924} |
| `xfcePanelPssKb` | {'int': 5924} |
| `xvfbPssKb` | {'int': 5924} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1326} |
| `kind` | {'str': 1326} |
| `source` | {'str': 1326} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5924 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
