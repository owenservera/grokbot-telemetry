# sandbox_telemetry_parse — 2026-12-16 21:30:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4038819 lines=8796
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3938 |
| `process_role_sample` | 3938 |
| `store_fuse_start` | 910 |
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
| `chromeBrowserPssKb` | {'int': 3938} |
| `chromeGpuPssKb` | {'int': 3938} |
| `chromeOtherPssKb` | {'int': 3938} |
| `chromeProcesses` | {'int': 3938} |
| `chromeProfiles` | {'int': 3938} |
| `chromeRendererMaxPssKb` | {'int': 3938} |
| `chromeRendererPssKb` | {'int': 3938} |
| `chromeRenderers` | {'int': 3938} |
| `chromeTabs` | {'int': 3938} |
| `chromeTabsProbedProfiles` | {'int': 3938} |
| `chromeUtilityPssKb` | {'int': 3938} |
| `desktopPssKb` | {'int': 3938} |
| `hostPssKb` | {'int': 3938} |
| `kind` | {'str': 3938} |
| `memAvailableKb` | {'int': 3938} |
| `memTotalKb` | {'int': 3938} |
| `otherPssKb` | {'int': 3938} |
| `processes` | {'int': 3938} |
| `pssFallbackProcesses` | {'int': 3938} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3938} |
| `boundedLogPssKb` | {'int': 3938} |
| `boxNodeOtherPssKb` | {'int': 3938} |
| `cookiePersistPssKb` | {'int': 3938} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3938} |
| `execDaemonWindowProcesses` | {'int': 3938} |
| `execDaemonWindowPssKb` | {'int': 3938} |
| `kind` | {'str': 3938} |
| `playwrightServerPssKb` | {'int': 3938} |
| `playwrightWorkerPssKb` | {'int': 3938} |
| `sandHostPssKb` | {'int': 3938} |
| `sessionSyncPssKb` | {'int': 3938} |
| `supervisorPssKb` | {'int': 3938} |
| `uaGovernorPssKb` | {'int': 3938} |
| `unrecognizedNodeProcesses` | {'int': 3938} |
| `unrecognizedNodePssKb` | {'int': 3938} |
| `webBotAuthPssKb` | {'int': 3938} |
| `windowRouterPssKb` | {'int': 3938} |
| `xfcePanelPssKb` | {'int': 3938} |
| `xvfbPssKb` | {'int': 3938} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 910} |
| `kind` | {'str': 910} |
| `source` | {'str': 910} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3938 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
