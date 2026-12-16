# sandbox_telemetry_parse — 2026-12-16 20:53:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4012006 lines=8737
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3912 |
| `process_role_sample` | 3912 |
| `store_fuse_start` | 903 |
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
| `chromeBrowserPssKb` | {'int': 3912} |
| `chromeGpuPssKb` | {'int': 3912} |
| `chromeOtherPssKb` | {'int': 3912} |
| `chromeProcesses` | {'int': 3912} |
| `chromeProfiles` | {'int': 3912} |
| `chromeRendererMaxPssKb` | {'int': 3912} |
| `chromeRendererPssKb` | {'int': 3912} |
| `chromeRenderers` | {'int': 3912} |
| `chromeTabs` | {'int': 3912} |
| `chromeTabsProbedProfiles` | {'int': 3912} |
| `chromeUtilityPssKb` | {'int': 3912} |
| `desktopPssKb` | {'int': 3912} |
| `hostPssKb` | {'int': 3912} |
| `kind` | {'str': 3912} |
| `memAvailableKb` | {'int': 3912} |
| `memTotalKb` | {'int': 3912} |
| `otherPssKb` | {'int': 3912} |
| `processes` | {'int': 3912} |
| `pssFallbackProcesses` | {'int': 3912} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3912} |
| `boundedLogPssKb` | {'int': 3912} |
| `boxNodeOtherPssKb` | {'int': 3912} |
| `cookiePersistPssKb` | {'int': 3912} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3912} |
| `execDaemonWindowProcesses` | {'int': 3912} |
| `execDaemonWindowPssKb` | {'int': 3912} |
| `kind` | {'str': 3912} |
| `playwrightServerPssKb` | {'int': 3912} |
| `playwrightWorkerPssKb` | {'int': 3912} |
| `sandHostPssKb` | {'int': 3912} |
| `sessionSyncPssKb` | {'int': 3912} |
| `supervisorPssKb` | {'int': 3912} |
| `uaGovernorPssKb` | {'int': 3912} |
| `unrecognizedNodeProcesses` | {'int': 3912} |
| `unrecognizedNodePssKb` | {'int': 3912} |
| `webBotAuthPssKb` | {'int': 3912} |
| `windowRouterPssKb` | {'int': 3912} |
| `xfcePanelPssKb` | {'int': 3912} |
| `xvfbPssKb` | {'int': 3912} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 903} |
| `kind` | {'str': 903} |
| `source` | {'str': 903} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3912 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
