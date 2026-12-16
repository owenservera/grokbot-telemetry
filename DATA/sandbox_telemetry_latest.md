# sandbox_telemetry_parse — 2026-12-16 21:10:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4024437 lines=8765
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3924 |
| `process_role_sample` | 3924 |
| `store_fuse_start` | 907 |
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
| `chromeBrowserPssKb` | {'int': 3924} |
| `chromeGpuPssKb` | {'int': 3924} |
| `chromeOtherPssKb` | {'int': 3924} |
| `chromeProcesses` | {'int': 3924} |
| `chromeProfiles` | {'int': 3924} |
| `chromeRendererMaxPssKb` | {'int': 3924} |
| `chromeRendererPssKb` | {'int': 3924} |
| `chromeRenderers` | {'int': 3924} |
| `chromeTabs` | {'int': 3924} |
| `chromeTabsProbedProfiles` | {'int': 3924} |
| `chromeUtilityPssKb` | {'int': 3924} |
| `desktopPssKb` | {'int': 3924} |
| `hostPssKb` | {'int': 3924} |
| `kind` | {'str': 3924} |
| `memAvailableKb` | {'int': 3924} |
| `memTotalKb` | {'int': 3924} |
| `otherPssKb` | {'int': 3924} |
| `processes` | {'int': 3924} |
| `pssFallbackProcesses` | {'int': 3924} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3924} |
| `boundedLogPssKb` | {'int': 3924} |
| `boxNodeOtherPssKb` | {'int': 3924} |
| `cookiePersistPssKb` | {'int': 3924} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3924} |
| `execDaemonWindowProcesses` | {'int': 3924} |
| `execDaemonWindowPssKb` | {'int': 3924} |
| `kind` | {'str': 3924} |
| `playwrightServerPssKb` | {'int': 3924} |
| `playwrightWorkerPssKb` | {'int': 3924} |
| `sandHostPssKb` | {'int': 3924} |
| `sessionSyncPssKb` | {'int': 3924} |
| `supervisorPssKb` | {'int': 3924} |
| `uaGovernorPssKb` | {'int': 3924} |
| `unrecognizedNodeProcesses` | {'int': 3924} |
| `unrecognizedNodePssKb` | {'int': 3924} |
| `webBotAuthPssKb` | {'int': 3924} |
| `windowRouterPssKb` | {'int': 3924} |
| `xfcePanelPssKb` | {'int': 3924} |
| `xvfbPssKb` | {'int': 3924} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 907} |
| `kind` | {'str': 907} |
| `source` | {'str': 907} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3924 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
