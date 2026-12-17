# sandbox_telemetry_parse — 2026-12-17 08:24:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4549900 lines=9892
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4436 |
| `process_role_sample` | 4436 |
| `store_fuse_start` | 1010 |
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
| `chromeBrowserPssKb` | {'int': 4436} |
| `chromeGpuPssKb` | {'int': 4436} |
| `chromeOtherPssKb` | {'int': 4436} |
| `chromeProcesses` | {'int': 4436} |
| `chromeProfiles` | {'int': 4436} |
| `chromeRendererMaxPssKb` | {'int': 4436} |
| `chromeRendererPssKb` | {'int': 4436} |
| `chromeRenderers` | {'int': 4436} |
| `chromeTabs` | {'int': 4436} |
| `chromeTabsProbedProfiles` | {'int': 4436} |
| `chromeUtilityPssKb` | {'int': 4436} |
| `desktopPssKb` | {'int': 4436} |
| `hostPssKb` | {'int': 4436} |
| `kind` | {'str': 4436} |
| `memAvailableKb` | {'int': 4436} |
| `memTotalKb` | {'int': 4436} |
| `otherPssKb` | {'int': 4436} |
| `processes` | {'int': 4436} |
| `pssFallbackProcesses` | {'int': 4436} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4436} |
| `boundedLogPssKb` | {'int': 4436} |
| `boxNodeOtherPssKb` | {'int': 4436} |
| `cookiePersistPssKb` | {'int': 4436} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4436} |
| `execDaemonWindowProcesses` | {'int': 4436} |
| `execDaemonWindowPssKb` | {'int': 4436} |
| `kind` | {'str': 4436} |
| `playwrightServerPssKb` | {'int': 4436} |
| `playwrightWorkerPssKb` | {'int': 4436} |
| `sandHostPssKb` | {'int': 4436} |
| `sessionSyncPssKb` | {'int': 4436} |
| `supervisorPssKb` | {'int': 4436} |
| `uaGovernorPssKb` | {'int': 4436} |
| `unrecognizedNodeProcesses` | {'int': 4436} |
| `unrecognizedNodePssKb` | {'int': 4436} |
| `webBotAuthPssKb` | {'int': 4436} |
| `windowRouterPssKb` | {'int': 4436} |
| `xfcePanelPssKb` | {'int': 4436} |
| `xvfbPssKb` | {'int': 4436} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1010} |
| `kind` | {'str': 1010} |
| `source` | {'str': 1010} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4436 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
