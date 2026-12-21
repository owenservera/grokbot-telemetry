# sandbox_telemetry_parse — 2026-12-21 20:33:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6891429 lines=14944
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6724 |
| `process_role_sample` | 6724 |
| `store_fuse_start` | 1484 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 6724} |
| `chromeGpuPssKb` | {'int': 6724} |
| `chromeOtherPssKb` | {'int': 6724} |
| `chromeProcesses` | {'int': 6724} |
| `chromeProfiles` | {'int': 6724} |
| `chromeRendererMaxPssKb` | {'int': 6724} |
| `chromeRendererPssKb` | {'int': 6724} |
| `chromeRenderers` | {'int': 6724} |
| `chromeTabs` | {'int': 6724} |
| `chromeTabsProbedProfiles` | {'int': 6724} |
| `chromeUtilityPssKb` | {'int': 6724} |
| `desktopPssKb` | {'int': 6724} |
| `hostPssKb` | {'int': 6724} |
| `kind` | {'str': 6724} |
| `memAvailableKb` | {'int': 6724} |
| `memTotalKb` | {'int': 6724} |
| `otherPssKb` | {'int': 6724} |
| `processes` | {'int': 6724} |
| `pssFallbackProcesses` | {'int': 6724} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6724} |
| `boundedLogPssKb` | {'int': 6724} |
| `boxNodeOtherPssKb` | {'int': 6724} |
| `cookiePersistPssKb` | {'int': 6724} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6724} |
| `execDaemonWindowProcesses` | {'int': 6724} |
| `execDaemonWindowPssKb` | {'int': 6724} |
| `kind` | {'str': 6724} |
| `playwrightServerPssKb` | {'int': 6724} |
| `playwrightWorkerPssKb` | {'int': 6724} |
| `sandHostPssKb` | {'int': 6724} |
| `sessionSyncPssKb` | {'int': 6724} |
| `supervisorPssKb` | {'int': 6724} |
| `uaGovernorPssKb` | {'int': 6724} |
| `unrecognizedNodeProcesses` | {'int': 6724} |
| `unrecognizedNodePssKb` | {'int': 6724} |
| `webBotAuthPssKb` | {'int': 6724} |
| `windowRouterPssKb` | {'int': 6724} |
| `xfcePanelPssKb` | {'int': 6724} |
| `xvfbPssKb` | {'int': 6724} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1484} |
| `kind` | {'str': 1484} |
| `source` | {'str': 1484} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6724 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
