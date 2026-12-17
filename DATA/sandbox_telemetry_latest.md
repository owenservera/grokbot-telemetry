# sandbox_telemetry_parse — 2026-12-17 19:06:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5038145 lines=10937
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4912 |
| `process_role_sample` | 4912 |
| `store_fuse_start` | 1103 |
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
| `chromeBrowserPssKb` | {'int': 4912} |
| `chromeGpuPssKb` | {'int': 4912} |
| `chromeOtherPssKb` | {'int': 4912} |
| `chromeProcesses` | {'int': 4912} |
| `chromeProfiles` | {'int': 4912} |
| `chromeRendererMaxPssKb` | {'int': 4912} |
| `chromeRendererPssKb` | {'int': 4912} |
| `chromeRenderers` | {'int': 4912} |
| `chromeTabs` | {'int': 4912} |
| `chromeTabsProbedProfiles` | {'int': 4912} |
| `chromeUtilityPssKb` | {'int': 4912} |
| `desktopPssKb` | {'int': 4912} |
| `hostPssKb` | {'int': 4912} |
| `kind` | {'str': 4912} |
| `memAvailableKb` | {'int': 4912} |
| `memTotalKb` | {'int': 4912} |
| `otherPssKb` | {'int': 4912} |
| `processes` | {'int': 4912} |
| `pssFallbackProcesses` | {'int': 4912} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4912} |
| `boundedLogPssKb` | {'int': 4912} |
| `boxNodeOtherPssKb` | {'int': 4912} |
| `cookiePersistPssKb` | {'int': 4912} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4912} |
| `execDaemonWindowProcesses` | {'int': 4912} |
| `execDaemonWindowPssKb` | {'int': 4912} |
| `kind` | {'str': 4912} |
| `playwrightServerPssKb` | {'int': 4912} |
| `playwrightWorkerPssKb` | {'int': 4912} |
| `sandHostPssKb` | {'int': 4912} |
| `sessionSyncPssKb` | {'int': 4912} |
| `supervisorPssKb` | {'int': 4912} |
| `uaGovernorPssKb` | {'int': 4912} |
| `unrecognizedNodeProcesses` | {'int': 4912} |
| `unrecognizedNodePssKb` | {'int': 4912} |
| `webBotAuthPssKb` | {'int': 4912} |
| `windowRouterPssKb` | {'int': 4912} |
| `xfcePanelPssKb` | {'int': 4912} |
| `xvfbPssKb` | {'int': 4912} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1103} |
| `kind` | {'str': 1103} |
| `source` | {'str': 1103} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4912 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
