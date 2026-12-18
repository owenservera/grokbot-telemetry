# sandbox_telemetry_parse — 2026-12-18 19:06:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6062049 lines=13158
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5912 |
| `process_role_sample` | 5912 |
| `store_fuse_start` | 1324 |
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
| `chromeBrowserPssKb` | {'int': 5912} |
| `chromeGpuPssKb` | {'int': 5912} |
| `chromeOtherPssKb` | {'int': 5912} |
| `chromeProcesses` | {'int': 5912} |
| `chromeProfiles` | {'int': 5912} |
| `chromeRendererMaxPssKb` | {'int': 5912} |
| `chromeRendererPssKb` | {'int': 5912} |
| `chromeRenderers` | {'int': 5912} |
| `chromeTabs` | {'int': 5912} |
| `chromeTabsProbedProfiles` | {'int': 5912} |
| `chromeUtilityPssKb` | {'int': 5912} |
| `desktopPssKb` | {'int': 5912} |
| `hostPssKb` | {'int': 5912} |
| `kind` | {'str': 5912} |
| `memAvailableKb` | {'int': 5912} |
| `memTotalKb` | {'int': 5912} |
| `otherPssKb` | {'int': 5912} |
| `processes` | {'int': 5912} |
| `pssFallbackProcesses` | {'int': 5912} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5912} |
| `boundedLogPssKb` | {'int': 5912} |
| `boxNodeOtherPssKb` | {'int': 5912} |
| `cookiePersistPssKb` | {'int': 5912} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5912} |
| `execDaemonWindowProcesses` | {'int': 5912} |
| `execDaemonWindowPssKb` | {'int': 5912} |
| `kind` | {'str': 5912} |
| `playwrightServerPssKb` | {'int': 5912} |
| `playwrightWorkerPssKb` | {'int': 5912} |
| `sandHostPssKb` | {'int': 5912} |
| `sessionSyncPssKb` | {'int': 5912} |
| `supervisorPssKb` | {'int': 5912} |
| `uaGovernorPssKb` | {'int': 5912} |
| `unrecognizedNodeProcesses` | {'int': 5912} |
| `unrecognizedNodePssKb` | {'int': 5912} |
| `webBotAuthPssKb` | {'int': 5912} |
| `windowRouterPssKb` | {'int': 5912} |
| `xfcePanelPssKb` | {'int': 5912} |
| `xvfbPssKb` | {'int': 5912} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1324} |
| `kind` | {'str': 1324} |
| `source` | {'str': 1324} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5912 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
