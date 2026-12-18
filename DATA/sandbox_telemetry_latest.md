# sandbox_telemetry_parse — 2026-12-18 17:01:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5976651 lines=12968
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5829 |
| `process_role_sample` | 5829 |
| `store_fuse_start` | 1300 |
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
| `chromeBrowserPssKb` | {'int': 5829} |
| `chromeGpuPssKb` | {'int': 5829} |
| `chromeOtherPssKb` | {'int': 5829} |
| `chromeProcesses` | {'int': 5829} |
| `chromeProfiles` | {'int': 5829} |
| `chromeRendererMaxPssKb` | {'int': 5829} |
| `chromeRendererPssKb` | {'int': 5829} |
| `chromeRenderers` | {'int': 5829} |
| `chromeTabs` | {'int': 5829} |
| `chromeTabsProbedProfiles` | {'int': 5829} |
| `chromeUtilityPssKb` | {'int': 5829} |
| `desktopPssKb` | {'int': 5829} |
| `hostPssKb` | {'int': 5829} |
| `kind` | {'str': 5829} |
| `memAvailableKb` | {'int': 5829} |
| `memTotalKb` | {'int': 5829} |
| `otherPssKb` | {'int': 5829} |
| `processes` | {'int': 5829} |
| `pssFallbackProcesses` | {'int': 5829} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5829} |
| `boundedLogPssKb` | {'int': 5829} |
| `boxNodeOtherPssKb` | {'int': 5829} |
| `cookiePersistPssKb` | {'int': 5829} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5829} |
| `execDaemonWindowProcesses` | {'int': 5829} |
| `execDaemonWindowPssKb` | {'int': 5829} |
| `kind` | {'str': 5829} |
| `playwrightServerPssKb` | {'int': 5829} |
| `playwrightWorkerPssKb` | {'int': 5829} |
| `sandHostPssKb` | {'int': 5829} |
| `sessionSyncPssKb` | {'int': 5829} |
| `supervisorPssKb` | {'int': 5829} |
| `uaGovernorPssKb` | {'int': 5829} |
| `unrecognizedNodeProcesses` | {'int': 5829} |
| `unrecognizedNodePssKb` | {'int': 5829} |
| `webBotAuthPssKb` | {'int': 5829} |
| `windowRouterPssKb` | {'int': 5829} |
| `xfcePanelPssKb` | {'int': 5829} |
| `xvfbPssKb` | {'int': 5829} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1300} |
| `kind` | {'str': 1300} |
| `source` | {'str': 1300} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5829 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
