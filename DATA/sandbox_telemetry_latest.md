# sandbox_telemetry_parse — 2026-12-17 15:05:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4856557 lines=10548
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4735 |
| `process_role_sample` | 4735 |
| `store_fuse_start` | 1068 |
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
| `chromeBrowserPssKb` | {'int': 4735} |
| `chromeGpuPssKb` | {'int': 4735} |
| `chromeOtherPssKb` | {'int': 4735} |
| `chromeProcesses` | {'int': 4735} |
| `chromeProfiles` | {'int': 4735} |
| `chromeRendererMaxPssKb` | {'int': 4735} |
| `chromeRendererPssKb` | {'int': 4735} |
| `chromeRenderers` | {'int': 4735} |
| `chromeTabs` | {'int': 4735} |
| `chromeTabsProbedProfiles` | {'int': 4735} |
| `chromeUtilityPssKb` | {'int': 4735} |
| `desktopPssKb` | {'int': 4735} |
| `hostPssKb` | {'int': 4735} |
| `kind` | {'str': 4735} |
| `memAvailableKb` | {'int': 4735} |
| `memTotalKb` | {'int': 4735} |
| `otherPssKb` | {'int': 4735} |
| `processes` | {'int': 4735} |
| `pssFallbackProcesses` | {'int': 4735} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4735} |
| `boundedLogPssKb` | {'int': 4735} |
| `boxNodeOtherPssKb` | {'int': 4735} |
| `cookiePersistPssKb` | {'int': 4735} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4735} |
| `execDaemonWindowProcesses` | {'int': 4735} |
| `execDaemonWindowPssKb` | {'int': 4735} |
| `kind` | {'str': 4735} |
| `playwrightServerPssKb` | {'int': 4735} |
| `playwrightWorkerPssKb` | {'int': 4735} |
| `sandHostPssKb` | {'int': 4735} |
| `sessionSyncPssKb` | {'int': 4735} |
| `supervisorPssKb` | {'int': 4735} |
| `uaGovernorPssKb` | {'int': 4735} |
| `unrecognizedNodeProcesses` | {'int': 4735} |
| `unrecognizedNodePssKb` | {'int': 4735} |
| `webBotAuthPssKb` | {'int': 4735} |
| `windowRouterPssKb` | {'int': 4735} |
| `xfcePanelPssKb` | {'int': 4735} |
| `xvfbPssKb` | {'int': 4735} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1068} |
| `kind` | {'str': 1068} |
| `source` | {'str': 1068} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4735 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
