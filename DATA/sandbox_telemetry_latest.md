# sandbox_telemetry_parse — 2026-12-23 07:09:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8335298 lines=18071
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8131 |
| `process_role_sample` | 8131 |
| `store_fuse_start` | 1797 |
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
| `chromeBrowserPssKb` | {'int': 8131} |
| `chromeGpuPssKb` | {'int': 8131} |
| `chromeOtherPssKb` | {'int': 8131} |
| `chromeProcesses` | {'int': 8131} |
| `chromeProfiles` | {'int': 8131} |
| `chromeRendererMaxPssKb` | {'int': 8131} |
| `chromeRendererPssKb` | {'int': 8131} |
| `chromeRenderers` | {'int': 8131} |
| `chromeTabs` | {'int': 8131} |
| `chromeTabsProbedProfiles` | {'int': 8131} |
| `chromeUtilityPssKb` | {'int': 8131} |
| `desktopPssKb` | {'int': 8131} |
| `hostPssKb` | {'int': 8131} |
| `kind` | {'str': 8131} |
| `memAvailableKb` | {'int': 8131} |
| `memTotalKb` | {'int': 8131} |
| `otherPssKb` | {'int': 8131} |
| `processes` | {'int': 8131} |
| `pssFallbackProcesses` | {'int': 8131} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 8131} |
| `boundedLogPssKb` | {'int': 8131} |
| `boxNodeOtherPssKb` | {'int': 8131} |
| `cookiePersistPssKb` | {'int': 8131} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 8131} |
| `execDaemonWindowProcesses` | {'int': 8131} |
| `execDaemonWindowPssKb` | {'int': 8131} |
| `kind` | {'str': 8131} |
| `playwrightServerPssKb` | {'int': 8131} |
| `playwrightWorkerPssKb` | {'int': 8131} |
| `sandHostPssKb` | {'int': 8131} |
| `sessionSyncPssKb` | {'int': 8131} |
| `supervisorPssKb` | {'int': 8131} |
| `uaGovernorPssKb` | {'int': 8131} |
| `unrecognizedNodeProcesses` | {'int': 8131} |
| `unrecognizedNodePssKb` | {'int': 8131} |
| `webBotAuthPssKb` | {'int': 8131} |
| `windowRouterPssKb` | {'int': 8131} |
| `xfcePanelPssKb` | {'int': 8131} |
| `xvfbPssKb` | {'int': 8131} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1797} |
| `kind` | {'str': 1797} |
| `source` | {'str': 1797} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=8131 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
