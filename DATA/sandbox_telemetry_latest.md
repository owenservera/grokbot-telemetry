# sandbox_telemetry_parse — 2026-12-17 10:43:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4650207 lines=10104
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4534 |
| `process_role_sample` | 4534 |
| `store_fuse_start` | 1026 |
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
| `chromeBrowserPssKb` | {'int': 4534} |
| `chromeGpuPssKb` | {'int': 4534} |
| `chromeOtherPssKb` | {'int': 4534} |
| `chromeProcesses` | {'int': 4534} |
| `chromeProfiles` | {'int': 4534} |
| `chromeRendererMaxPssKb` | {'int': 4534} |
| `chromeRendererPssKb` | {'int': 4534} |
| `chromeRenderers` | {'int': 4534} |
| `chromeTabs` | {'int': 4534} |
| `chromeTabsProbedProfiles` | {'int': 4534} |
| `chromeUtilityPssKb` | {'int': 4534} |
| `desktopPssKb` | {'int': 4534} |
| `hostPssKb` | {'int': 4534} |
| `kind` | {'str': 4534} |
| `memAvailableKb` | {'int': 4534} |
| `memTotalKb` | {'int': 4534} |
| `otherPssKb` | {'int': 4534} |
| `processes` | {'int': 4534} |
| `pssFallbackProcesses` | {'int': 4534} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4534} |
| `boundedLogPssKb` | {'int': 4534} |
| `boxNodeOtherPssKb` | {'int': 4534} |
| `cookiePersistPssKb` | {'int': 4534} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4534} |
| `execDaemonWindowProcesses` | {'int': 4534} |
| `execDaemonWindowPssKb` | {'int': 4534} |
| `kind` | {'str': 4534} |
| `playwrightServerPssKb` | {'int': 4534} |
| `playwrightWorkerPssKb` | {'int': 4534} |
| `sandHostPssKb` | {'int': 4534} |
| `sessionSyncPssKb` | {'int': 4534} |
| `supervisorPssKb` | {'int': 4534} |
| `uaGovernorPssKb` | {'int': 4534} |
| `unrecognizedNodeProcesses` | {'int': 4534} |
| `unrecognizedNodePssKb` | {'int': 4534} |
| `webBotAuthPssKb` | {'int': 4534} |
| `windowRouterPssKb` | {'int': 4534} |
| `xfcePanelPssKb` | {'int': 4534} |
| `xvfbPssKb` | {'int': 4534} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1026} |
| `kind` | {'str': 1026} |
| `source` | {'str': 1026} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4534 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
