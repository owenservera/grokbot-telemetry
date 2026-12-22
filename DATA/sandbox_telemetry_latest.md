# sandbox_telemetry_parse — 2026-12-22 19:44:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7846658 lines=17022
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7655 |
| `process_role_sample` | 7655 |
| `store_fuse_start` | 1700 |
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
| `chromeBrowserPssKb` | {'int': 7655} |
| `chromeGpuPssKb` | {'int': 7655} |
| `chromeOtherPssKb` | {'int': 7655} |
| `chromeProcesses` | {'int': 7655} |
| `chromeProfiles` | {'int': 7655} |
| `chromeRendererMaxPssKb` | {'int': 7655} |
| `chromeRendererPssKb` | {'int': 7655} |
| `chromeRenderers` | {'int': 7655} |
| `chromeTabs` | {'int': 7655} |
| `chromeTabsProbedProfiles` | {'int': 7655} |
| `chromeUtilityPssKb` | {'int': 7655} |
| `desktopPssKb` | {'int': 7655} |
| `hostPssKb` | {'int': 7655} |
| `kind` | {'str': 7655} |
| `memAvailableKb` | {'int': 7655} |
| `memTotalKb` | {'int': 7655} |
| `otherPssKb` | {'int': 7655} |
| `processes` | {'int': 7655} |
| `pssFallbackProcesses` | {'int': 7655} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7655} |
| `boundedLogPssKb` | {'int': 7655} |
| `boxNodeOtherPssKb` | {'int': 7655} |
| `cookiePersistPssKb` | {'int': 7655} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7655} |
| `execDaemonWindowProcesses` | {'int': 7655} |
| `execDaemonWindowPssKb` | {'int': 7655} |
| `kind` | {'str': 7655} |
| `playwrightServerPssKb` | {'int': 7655} |
| `playwrightWorkerPssKb` | {'int': 7655} |
| `sandHostPssKb` | {'int': 7655} |
| `sessionSyncPssKb` | {'int': 7655} |
| `supervisorPssKb` | {'int': 7655} |
| `uaGovernorPssKb` | {'int': 7655} |
| `unrecognizedNodeProcesses` | {'int': 7655} |
| `unrecognizedNodePssKb` | {'int': 7655} |
| `webBotAuthPssKb` | {'int': 7655} |
| `windowRouterPssKb` | {'int': 7655} |
| `xfcePanelPssKb` | {'int': 7655} |
| `xvfbPssKb` | {'int': 7655} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1700} |
| `kind` | {'str': 1700} |
| `source` | {'str': 1700} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7655 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
