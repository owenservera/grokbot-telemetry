# sandbox_telemetry_parse — 2026-12-18 04:43:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5466135 lines=11856
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5330 |
| `process_role_sample` | 5330 |
| `store_fuse_start` | 1186 |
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
| `chromeBrowserPssKb` | {'int': 5330} |
| `chromeGpuPssKb` | {'int': 5330} |
| `chromeOtherPssKb` | {'int': 5330} |
| `chromeProcesses` | {'int': 5330} |
| `chromeProfiles` | {'int': 5330} |
| `chromeRendererMaxPssKb` | {'int': 5330} |
| `chromeRendererPssKb` | {'int': 5330} |
| `chromeRenderers` | {'int': 5330} |
| `chromeTabs` | {'int': 5330} |
| `chromeTabsProbedProfiles` | {'int': 5330} |
| `chromeUtilityPssKb` | {'int': 5330} |
| `desktopPssKb` | {'int': 5330} |
| `hostPssKb` | {'int': 5330} |
| `kind` | {'str': 5330} |
| `memAvailableKb` | {'int': 5330} |
| `memTotalKb` | {'int': 5330} |
| `otherPssKb` | {'int': 5330} |
| `processes` | {'int': 5330} |
| `pssFallbackProcesses` | {'int': 5330} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5330} |
| `boundedLogPssKb` | {'int': 5330} |
| `boxNodeOtherPssKb` | {'int': 5330} |
| `cookiePersistPssKb` | {'int': 5330} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5330} |
| `execDaemonWindowProcesses` | {'int': 5330} |
| `execDaemonWindowPssKb` | {'int': 5330} |
| `kind` | {'str': 5330} |
| `playwrightServerPssKb` | {'int': 5330} |
| `playwrightWorkerPssKb` | {'int': 5330} |
| `sandHostPssKb` | {'int': 5330} |
| `sessionSyncPssKb` | {'int': 5330} |
| `supervisorPssKb` | {'int': 5330} |
| `uaGovernorPssKb` | {'int': 5330} |
| `unrecognizedNodeProcesses` | {'int': 5330} |
| `unrecognizedNodePssKb` | {'int': 5330} |
| `webBotAuthPssKb` | {'int': 5330} |
| `windowRouterPssKb` | {'int': 5330} |
| `xfcePanelPssKb` | {'int': 5330} |
| `xvfbPssKb` | {'int': 5330} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1186} |
| `kind` | {'str': 1186} |
| `source` | {'str': 1186} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5330 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
