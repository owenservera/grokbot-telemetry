# sandbox_telemetry_parse — 2026-12-16 12:59:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3643592 lines=7959
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3552 |
| `process_role_sample` | 3552 |
| `store_fuse_start` | 845 |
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
| `chromeBrowserPssKb` | {'int': 3552} |
| `chromeGpuPssKb` | {'int': 3552} |
| `chromeOtherPssKb` | {'int': 3552} |
| `chromeProcesses` | {'int': 3552} |
| `chromeProfiles` | {'int': 3552} |
| `chromeRendererMaxPssKb` | {'int': 3552} |
| `chromeRendererPssKb` | {'int': 3552} |
| `chromeRenderers` | {'int': 3552} |
| `chromeTabs` | {'int': 3552} |
| `chromeTabsProbedProfiles` | {'int': 3552} |
| `chromeUtilityPssKb` | {'int': 3552} |
| `desktopPssKb` | {'int': 3552} |
| `hostPssKb` | {'int': 3552} |
| `kind` | {'str': 3552} |
| `memAvailableKb` | {'int': 3552} |
| `memTotalKb` | {'int': 3552} |
| `otherPssKb` | {'int': 3552} |
| `processes` | {'int': 3552} |
| `pssFallbackProcesses` | {'int': 3552} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3552} |
| `boundedLogPssKb` | {'int': 3552} |
| `boxNodeOtherPssKb` | {'int': 3552} |
| `cookiePersistPssKb` | {'int': 3552} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3552} |
| `execDaemonWindowProcesses` | {'int': 3552} |
| `execDaemonWindowPssKb` | {'int': 3552} |
| `kind` | {'str': 3552} |
| `playwrightServerPssKb` | {'int': 3552} |
| `playwrightWorkerPssKb` | {'int': 3552} |
| `sandHostPssKb` | {'int': 3552} |
| `sessionSyncPssKb` | {'int': 3552} |
| `supervisorPssKb` | {'int': 3552} |
| `uaGovernorPssKb` | {'int': 3552} |
| `unrecognizedNodeProcesses` | {'int': 3552} |
| `unrecognizedNodePssKb` | {'int': 3552} |
| `webBotAuthPssKb` | {'int': 3552} |
| `windowRouterPssKb` | {'int': 3552} |
| `xfcePanelPssKb` | {'int': 3552} |
| `xvfbPssKb` | {'int': 3552} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 845} |
| `kind` | {'str': 845} |
| `source` | {'str': 845} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3552 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
