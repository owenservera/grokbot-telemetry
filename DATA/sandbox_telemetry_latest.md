# sandbox_telemetry_parse — 2026-12-17 13:08:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4771075 lines=10361
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4652 |
| `process_role_sample` | 4652 |
| `store_fuse_start` | 1047 |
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
| `chromeBrowserPssKb` | {'int': 4652} |
| `chromeGpuPssKb` | {'int': 4652} |
| `chromeOtherPssKb` | {'int': 4652} |
| `chromeProcesses` | {'int': 4652} |
| `chromeProfiles` | {'int': 4652} |
| `chromeRendererMaxPssKb` | {'int': 4652} |
| `chromeRendererPssKb` | {'int': 4652} |
| `chromeRenderers` | {'int': 4652} |
| `chromeTabs` | {'int': 4652} |
| `chromeTabsProbedProfiles` | {'int': 4652} |
| `chromeUtilityPssKb` | {'int': 4652} |
| `desktopPssKb` | {'int': 4652} |
| `hostPssKb` | {'int': 4652} |
| `kind` | {'str': 4652} |
| `memAvailableKb` | {'int': 4652} |
| `memTotalKb` | {'int': 4652} |
| `otherPssKb` | {'int': 4652} |
| `processes` | {'int': 4652} |
| `pssFallbackProcesses` | {'int': 4652} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4652} |
| `boundedLogPssKb` | {'int': 4652} |
| `boxNodeOtherPssKb` | {'int': 4652} |
| `cookiePersistPssKb` | {'int': 4652} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4652} |
| `execDaemonWindowProcesses` | {'int': 4652} |
| `execDaemonWindowPssKb` | {'int': 4652} |
| `kind` | {'str': 4652} |
| `playwrightServerPssKb` | {'int': 4652} |
| `playwrightWorkerPssKb` | {'int': 4652} |
| `sandHostPssKb` | {'int': 4652} |
| `sessionSyncPssKb` | {'int': 4652} |
| `supervisorPssKb` | {'int': 4652} |
| `uaGovernorPssKb` | {'int': 4652} |
| `unrecognizedNodeProcesses` | {'int': 4652} |
| `unrecognizedNodePssKb` | {'int': 4652} |
| `webBotAuthPssKb` | {'int': 4652} |
| `windowRouterPssKb` | {'int': 4652} |
| `xfcePanelPssKb` | {'int': 4652} |
| `xvfbPssKb` | {'int': 4652} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1047} |
| `kind` | {'str': 1047} |
| `source` | {'str': 1047} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4652 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
