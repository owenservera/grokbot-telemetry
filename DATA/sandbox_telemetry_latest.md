# sandbox_telemetry_parse — 2026-12-18 06:24:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5533789 lines=12005
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5396 |
| `process_role_sample` | 5396 |
| `store_fuse_start` | 1203 |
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
| `chromeBrowserPssKb` | {'int': 5396} |
| `chromeGpuPssKb` | {'int': 5396} |
| `chromeOtherPssKb` | {'int': 5396} |
| `chromeProcesses` | {'int': 5396} |
| `chromeProfiles` | {'int': 5396} |
| `chromeRendererMaxPssKb` | {'int': 5396} |
| `chromeRendererPssKb` | {'int': 5396} |
| `chromeRenderers` | {'int': 5396} |
| `chromeTabs` | {'int': 5396} |
| `chromeTabsProbedProfiles` | {'int': 5396} |
| `chromeUtilityPssKb` | {'int': 5396} |
| `desktopPssKb` | {'int': 5396} |
| `hostPssKb` | {'int': 5396} |
| `kind` | {'str': 5396} |
| `memAvailableKb` | {'int': 5396} |
| `memTotalKb` | {'int': 5396} |
| `otherPssKb` | {'int': 5396} |
| `processes` | {'int': 5396} |
| `pssFallbackProcesses` | {'int': 5396} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5396} |
| `boundedLogPssKb` | {'int': 5396} |
| `boxNodeOtherPssKb` | {'int': 5396} |
| `cookiePersistPssKb` | {'int': 5396} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5396} |
| `execDaemonWindowProcesses` | {'int': 5396} |
| `execDaemonWindowPssKb` | {'int': 5396} |
| `kind` | {'str': 5396} |
| `playwrightServerPssKb` | {'int': 5396} |
| `playwrightWorkerPssKb` | {'int': 5396} |
| `sandHostPssKb` | {'int': 5396} |
| `sessionSyncPssKb` | {'int': 5396} |
| `supervisorPssKb` | {'int': 5396} |
| `uaGovernorPssKb` | {'int': 5396} |
| `unrecognizedNodeProcesses` | {'int': 5396} |
| `unrecognizedNodePssKb` | {'int': 5396} |
| `webBotAuthPssKb` | {'int': 5396} |
| `windowRouterPssKb` | {'int': 5396} |
| `xfcePanelPssKb` | {'int': 5396} |
| `xvfbPssKb` | {'int': 5396} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1203} |
| `kind` | {'str': 1203} |
| `source` | {'str': 1203} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5396 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
