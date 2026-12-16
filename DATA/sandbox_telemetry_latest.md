# sandbox_telemetry_parse — 2026-12-16 18:45:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3911703 lines=8525
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3814 |
| `process_role_sample` | 3814 |
| `store_fuse_start` | 887 |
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
| `chromeBrowserPssKb` | {'int': 3814} |
| `chromeGpuPssKb` | {'int': 3814} |
| `chromeOtherPssKb` | {'int': 3814} |
| `chromeProcesses` | {'int': 3814} |
| `chromeProfiles` | {'int': 3814} |
| `chromeRendererMaxPssKb` | {'int': 3814} |
| `chromeRendererPssKb` | {'int': 3814} |
| `chromeRenderers` | {'int': 3814} |
| `chromeTabs` | {'int': 3814} |
| `chromeTabsProbedProfiles` | {'int': 3814} |
| `chromeUtilityPssKb` | {'int': 3814} |
| `desktopPssKb` | {'int': 3814} |
| `hostPssKb` | {'int': 3814} |
| `kind` | {'str': 3814} |
| `memAvailableKb` | {'int': 3814} |
| `memTotalKb` | {'int': 3814} |
| `otherPssKb` | {'int': 3814} |
| `processes` | {'int': 3814} |
| `pssFallbackProcesses` | {'int': 3814} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3814} |
| `boundedLogPssKb` | {'int': 3814} |
| `boxNodeOtherPssKb` | {'int': 3814} |
| `cookiePersistPssKb` | {'int': 3814} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3814} |
| `execDaemonWindowProcesses` | {'int': 3814} |
| `execDaemonWindowPssKb` | {'int': 3814} |
| `kind` | {'str': 3814} |
| `playwrightServerPssKb` | {'int': 3814} |
| `playwrightWorkerPssKb` | {'int': 3814} |
| `sandHostPssKb` | {'int': 3814} |
| `sessionSyncPssKb` | {'int': 3814} |
| `supervisorPssKb` | {'int': 3814} |
| `uaGovernorPssKb` | {'int': 3814} |
| `unrecognizedNodeProcesses` | {'int': 3814} |
| `unrecognizedNodePssKb` | {'int': 3814} |
| `webBotAuthPssKb` | {'int': 3814} |
| `windowRouterPssKb` | {'int': 3814} |
| `xfcePanelPssKb` | {'int': 3814} |
| `xvfbPssKb` | {'int': 3814} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 887} |
| `kind` | {'str': 887} |
| `source` | {'str': 887} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3814 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
