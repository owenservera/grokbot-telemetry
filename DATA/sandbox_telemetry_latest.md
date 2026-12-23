# sandbox_telemetry_parse — 2026-12-23 02:35:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8123857 lines=17629
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7924 |
| `process_role_sample` | 7924 |
| `store_fuse_start` | 1769 |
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
| `chromeBrowserPssKb` | {'int': 7924} |
| `chromeGpuPssKb` | {'int': 7924} |
| `chromeOtherPssKb` | {'int': 7924} |
| `chromeProcesses` | {'int': 7924} |
| `chromeProfiles` | {'int': 7924} |
| `chromeRendererMaxPssKb` | {'int': 7924} |
| `chromeRendererPssKb` | {'int': 7924} |
| `chromeRenderers` | {'int': 7924} |
| `chromeTabs` | {'int': 7924} |
| `chromeTabsProbedProfiles` | {'int': 7924} |
| `chromeUtilityPssKb` | {'int': 7924} |
| `desktopPssKb` | {'int': 7924} |
| `hostPssKb` | {'int': 7924} |
| `kind` | {'str': 7924} |
| `memAvailableKb` | {'int': 7924} |
| `memTotalKb` | {'int': 7924} |
| `otherPssKb` | {'int': 7924} |
| `processes` | {'int': 7924} |
| `pssFallbackProcesses` | {'int': 7924} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7924} |
| `boundedLogPssKb` | {'int': 7924} |
| `boxNodeOtherPssKb` | {'int': 7924} |
| `cookiePersistPssKb` | {'int': 7924} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7924} |
| `execDaemonWindowProcesses` | {'int': 7924} |
| `execDaemonWindowPssKb` | {'int': 7924} |
| `kind` | {'str': 7924} |
| `playwrightServerPssKb` | {'int': 7924} |
| `playwrightWorkerPssKb` | {'int': 7924} |
| `sandHostPssKb` | {'int': 7924} |
| `sessionSyncPssKb` | {'int': 7924} |
| `supervisorPssKb` | {'int': 7924} |
| `uaGovernorPssKb` | {'int': 7924} |
| `unrecognizedNodeProcesses` | {'int': 7924} |
| `unrecognizedNodePssKb` | {'int': 7924} |
| `webBotAuthPssKb` | {'int': 7924} |
| `windowRouterPssKb` | {'int': 7924} |
| `xfcePanelPssKb` | {'int': 7924} |
| `xvfbPssKb` | {'int': 7924} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1769} |
| `kind` | {'str': 1769} |
| `source` | {'str': 1769} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7924 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
