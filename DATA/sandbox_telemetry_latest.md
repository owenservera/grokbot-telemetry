# sandbox_telemetry_parse — 2026-12-18 11:25:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5757084 lines=12482
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5615 |
| `process_role_sample` | 5615 |
| `store_fuse_start` | 1242 |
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
| `chromeBrowserPssKb` | {'int': 5615} |
| `chromeGpuPssKb` | {'int': 5615} |
| `chromeOtherPssKb` | {'int': 5615} |
| `chromeProcesses` | {'int': 5615} |
| `chromeProfiles` | {'int': 5615} |
| `chromeRendererMaxPssKb` | {'int': 5615} |
| `chromeRendererPssKb` | {'int': 5615} |
| `chromeRenderers` | {'int': 5615} |
| `chromeTabs` | {'int': 5615} |
| `chromeTabsProbedProfiles` | {'int': 5615} |
| `chromeUtilityPssKb` | {'int': 5615} |
| `desktopPssKb` | {'int': 5615} |
| `hostPssKb` | {'int': 5615} |
| `kind` | {'str': 5615} |
| `memAvailableKb` | {'int': 5615} |
| `memTotalKb` | {'int': 5615} |
| `otherPssKb` | {'int': 5615} |
| `processes` | {'int': 5615} |
| `pssFallbackProcesses` | {'int': 5615} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5615} |
| `boundedLogPssKb` | {'int': 5615} |
| `boxNodeOtherPssKb` | {'int': 5615} |
| `cookiePersistPssKb` | {'int': 5615} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5615} |
| `execDaemonWindowProcesses` | {'int': 5615} |
| `execDaemonWindowPssKb` | {'int': 5615} |
| `kind` | {'str': 5615} |
| `playwrightServerPssKb` | {'int': 5615} |
| `playwrightWorkerPssKb` | {'int': 5615} |
| `sandHostPssKb` | {'int': 5615} |
| `sessionSyncPssKb` | {'int': 5615} |
| `supervisorPssKb` | {'int': 5615} |
| `uaGovernorPssKb` | {'int': 5615} |
| `unrecognizedNodeProcesses` | {'int': 5615} |
| `unrecognizedNodePssKb` | {'int': 5615} |
| `webBotAuthPssKb` | {'int': 5615} |
| `windowRouterPssKb` | {'int': 5615} |
| `xfcePanelPssKb` | {'int': 5615} |
| `xvfbPssKb` | {'int': 5615} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1242} |
| `kind` | {'str': 1242} |
| `source` | {'str': 1242} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5615 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
