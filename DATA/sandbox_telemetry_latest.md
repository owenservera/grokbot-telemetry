# sandbox_telemetry_parse — 2026-12-15 16:31:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2759121 lines=6054
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2691 |
| `process_role_sample` | 2691 |
| `store_fuse_start` | 662 |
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
| `chromeBrowserPssKb` | {'int': 2691} |
| `chromeGpuPssKb` | {'int': 2691} |
| `chromeOtherPssKb` | {'int': 2691} |
| `chromeProcesses` | {'int': 2691} |
| `chromeProfiles` | {'int': 2691} |
| `chromeRendererMaxPssKb` | {'int': 2691} |
| `chromeRendererPssKb` | {'int': 2691} |
| `chromeRenderers` | {'int': 2691} |
| `chromeTabs` | {'int': 2691} |
| `chromeTabsProbedProfiles` | {'int': 2691} |
| `chromeUtilityPssKb` | {'int': 2691} |
| `desktopPssKb` | {'int': 2691} |
| `hostPssKb` | {'int': 2691} |
| `kind` | {'str': 2691} |
| `memAvailableKb` | {'int': 2691} |
| `memTotalKb` | {'int': 2691} |
| `otherPssKb` | {'int': 2691} |
| `processes` | {'int': 2691} |
| `pssFallbackProcesses` | {'int': 2691} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2691} |
| `boundedLogPssKb` | {'int': 2691} |
| `boxNodeOtherPssKb` | {'int': 2691} |
| `cookiePersistPssKb` | {'int': 2691} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2691} |
| `execDaemonWindowProcesses` | {'int': 2691} |
| `execDaemonWindowPssKb` | {'int': 2691} |
| `kind` | {'str': 2691} |
| `playwrightServerPssKb` | {'int': 2691} |
| `playwrightWorkerPssKb` | {'int': 2691} |
| `sandHostPssKb` | {'int': 2691} |
| `sessionSyncPssKb` | {'int': 2691} |
| `supervisorPssKb` | {'int': 2691} |
| `uaGovernorPssKb` | {'int': 2691} |
| `unrecognizedNodeProcesses` | {'int': 2691} |
| `unrecognizedNodePssKb` | {'int': 2691} |
| `webBotAuthPssKb` | {'int': 2691} |
| `windowRouterPssKb` | {'int': 2691} |
| `xfcePanelPssKb` | {'int': 2691} |
| `xvfbPssKb` | {'int': 2691} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 662} |
| `kind` | {'str': 662} |
| `source` | {'str': 662} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2691 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
