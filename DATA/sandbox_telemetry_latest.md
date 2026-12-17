# sandbox_telemetry_parse — 2026-12-18 00:50:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5287739 lines=11476
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5155 |
| `process_role_sample` | 5155 |
| `store_fuse_start` | 1156 |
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
| `chromeBrowserPssKb` | {'int': 5155} |
| `chromeGpuPssKb` | {'int': 5155} |
| `chromeOtherPssKb` | {'int': 5155} |
| `chromeProcesses` | {'int': 5155} |
| `chromeProfiles` | {'int': 5155} |
| `chromeRendererMaxPssKb` | {'int': 5155} |
| `chromeRendererPssKb` | {'int': 5155} |
| `chromeRenderers` | {'int': 5155} |
| `chromeTabs` | {'int': 5155} |
| `chromeTabsProbedProfiles` | {'int': 5155} |
| `chromeUtilityPssKb` | {'int': 5155} |
| `desktopPssKb` | {'int': 5155} |
| `hostPssKb` | {'int': 5155} |
| `kind` | {'str': 5155} |
| `memAvailableKb` | {'int': 5155} |
| `memTotalKb` | {'int': 5155} |
| `otherPssKb` | {'int': 5155} |
| `processes` | {'int': 5155} |
| `pssFallbackProcesses` | {'int': 5155} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5155} |
| `boundedLogPssKb` | {'int': 5155} |
| `boxNodeOtherPssKb` | {'int': 5155} |
| `cookiePersistPssKb` | {'int': 5155} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5155} |
| `execDaemonWindowProcesses` | {'int': 5155} |
| `execDaemonWindowPssKb` | {'int': 5155} |
| `kind` | {'str': 5155} |
| `playwrightServerPssKb` | {'int': 5155} |
| `playwrightWorkerPssKb` | {'int': 5155} |
| `sandHostPssKb` | {'int': 5155} |
| `sessionSyncPssKb` | {'int': 5155} |
| `supervisorPssKb` | {'int': 5155} |
| `uaGovernorPssKb` | {'int': 5155} |
| `unrecognizedNodeProcesses` | {'int': 5155} |
| `unrecognizedNodePssKb` | {'int': 5155} |
| `webBotAuthPssKb` | {'int': 5155} |
| `windowRouterPssKb` | {'int': 5155} |
| `xfcePanelPssKb` | {'int': 5155} |
| `xvfbPssKb` | {'int': 5155} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1156} |
| `kind` | {'str': 1156} |
| `source` | {'str': 1156} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5155 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
