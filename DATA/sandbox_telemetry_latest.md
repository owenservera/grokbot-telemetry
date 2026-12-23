# sandbox_telemetry_parse — 2026-12-23 02:08:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8104410 lines=17588
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7905 |
| `process_role_sample` | 7905 |
| `store_fuse_start` | 1766 |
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
| `chromeBrowserPssKb` | {'int': 7905} |
| `chromeGpuPssKb` | {'int': 7905} |
| `chromeOtherPssKb` | {'int': 7905} |
| `chromeProcesses` | {'int': 7905} |
| `chromeProfiles` | {'int': 7905} |
| `chromeRendererMaxPssKb` | {'int': 7905} |
| `chromeRendererPssKb` | {'int': 7905} |
| `chromeRenderers` | {'int': 7905} |
| `chromeTabs` | {'int': 7905} |
| `chromeTabsProbedProfiles` | {'int': 7905} |
| `chromeUtilityPssKb` | {'int': 7905} |
| `desktopPssKb` | {'int': 7905} |
| `hostPssKb` | {'int': 7905} |
| `kind` | {'str': 7905} |
| `memAvailableKb` | {'int': 7905} |
| `memTotalKb` | {'int': 7905} |
| `otherPssKb` | {'int': 7905} |
| `processes` | {'int': 7905} |
| `pssFallbackProcesses` | {'int': 7905} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7905} |
| `boundedLogPssKb` | {'int': 7905} |
| `boxNodeOtherPssKb` | {'int': 7905} |
| `cookiePersistPssKb` | {'int': 7905} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7905} |
| `execDaemonWindowProcesses` | {'int': 7905} |
| `execDaemonWindowPssKb` | {'int': 7905} |
| `kind` | {'str': 7905} |
| `playwrightServerPssKb` | {'int': 7905} |
| `playwrightWorkerPssKb` | {'int': 7905} |
| `sandHostPssKb` | {'int': 7905} |
| `sessionSyncPssKb` | {'int': 7905} |
| `supervisorPssKb` | {'int': 7905} |
| `uaGovernorPssKb` | {'int': 7905} |
| `unrecognizedNodeProcesses` | {'int': 7905} |
| `unrecognizedNodePssKb` | {'int': 7905} |
| `webBotAuthPssKb` | {'int': 7905} |
| `windowRouterPssKb` | {'int': 7905} |
| `xfcePanelPssKb` | {'int': 7905} |
| `xvfbPssKb` | {'int': 7905} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1766} |
| `kind` | {'str': 1766} |
| `source` | {'str': 1766} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7905 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
