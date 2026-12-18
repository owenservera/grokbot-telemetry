# sandbox_telemetry_parse — 2026-12-18 01:08:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5295038 lines=11493
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5162 |
| `process_role_sample` | 5162 |
| `store_fuse_start` | 1159 |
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
| `chromeBrowserPssKb` | {'int': 5162} |
| `chromeGpuPssKb` | {'int': 5162} |
| `chromeOtherPssKb` | {'int': 5162} |
| `chromeProcesses` | {'int': 5162} |
| `chromeProfiles` | {'int': 5162} |
| `chromeRendererMaxPssKb` | {'int': 5162} |
| `chromeRendererPssKb` | {'int': 5162} |
| `chromeRenderers` | {'int': 5162} |
| `chromeTabs` | {'int': 5162} |
| `chromeTabsProbedProfiles` | {'int': 5162} |
| `chromeUtilityPssKb` | {'int': 5162} |
| `desktopPssKb` | {'int': 5162} |
| `hostPssKb` | {'int': 5162} |
| `kind` | {'str': 5162} |
| `memAvailableKb` | {'int': 5162} |
| `memTotalKb` | {'int': 5162} |
| `otherPssKb` | {'int': 5162} |
| `processes` | {'int': 5162} |
| `pssFallbackProcesses` | {'int': 5162} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5162} |
| `boundedLogPssKb` | {'int': 5162} |
| `boxNodeOtherPssKb` | {'int': 5162} |
| `cookiePersistPssKb` | {'int': 5162} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5162} |
| `execDaemonWindowProcesses` | {'int': 5162} |
| `execDaemonWindowPssKb` | {'int': 5162} |
| `kind` | {'str': 5162} |
| `playwrightServerPssKb` | {'int': 5162} |
| `playwrightWorkerPssKb` | {'int': 5162} |
| `sandHostPssKb` | {'int': 5162} |
| `sessionSyncPssKb` | {'int': 5162} |
| `supervisorPssKb` | {'int': 5162} |
| `uaGovernorPssKb` | {'int': 5162} |
| `unrecognizedNodeProcesses` | {'int': 5162} |
| `unrecognizedNodePssKb` | {'int': 5162} |
| `webBotAuthPssKb` | {'int': 5162} |
| `windowRouterPssKb` | {'int': 5162} |
| `xfcePanelPssKb` | {'int': 5162} |
| `xvfbPssKb` | {'int': 5162} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1159} |
| `kind` | {'str': 1159} |
| `source` | {'str': 1159} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5162 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
