# sandbox_telemetry_parse — 2026-12-18 21:22:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6153913 lines=13356
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6002 |
| `process_role_sample` | 6002 |
| `store_fuse_start` | 1342 |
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
| `chromeBrowserPssKb` | {'int': 6002} |
| `chromeGpuPssKb` | {'int': 6002} |
| `chromeOtherPssKb` | {'int': 6002} |
| `chromeProcesses` | {'int': 6002} |
| `chromeProfiles` | {'int': 6002} |
| `chromeRendererMaxPssKb` | {'int': 6002} |
| `chromeRendererPssKb` | {'int': 6002} |
| `chromeRenderers` | {'int': 6002} |
| `chromeTabs` | {'int': 6002} |
| `chromeTabsProbedProfiles` | {'int': 6002} |
| `chromeUtilityPssKb` | {'int': 6002} |
| `desktopPssKb` | {'int': 6002} |
| `hostPssKb` | {'int': 6002} |
| `kind` | {'str': 6002} |
| `memAvailableKb` | {'int': 6002} |
| `memTotalKb` | {'int': 6002} |
| `otherPssKb` | {'int': 6002} |
| `processes` | {'int': 6002} |
| `pssFallbackProcesses` | {'int': 6002} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6002} |
| `boundedLogPssKb` | {'int': 6002} |
| `boxNodeOtherPssKb` | {'int': 6002} |
| `cookiePersistPssKb` | {'int': 6002} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6002} |
| `execDaemonWindowProcesses` | {'int': 6002} |
| `execDaemonWindowPssKb` | {'int': 6002} |
| `kind` | {'str': 6002} |
| `playwrightServerPssKb` | {'int': 6002} |
| `playwrightWorkerPssKb` | {'int': 6002} |
| `sandHostPssKb` | {'int': 6002} |
| `sessionSyncPssKb` | {'int': 6002} |
| `supervisorPssKb` | {'int': 6002} |
| `uaGovernorPssKb` | {'int': 6002} |
| `unrecognizedNodeProcesses` | {'int': 6002} |
| `unrecognizedNodePssKb` | {'int': 6002} |
| `webBotAuthPssKb` | {'int': 6002} |
| `windowRouterPssKb` | {'int': 6002} |
| `xfcePanelPssKb` | {'int': 6002} |
| `xvfbPssKb` | {'int': 6002} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1342} |
| `kind` | {'str': 1342} |
| `source` | {'str': 1342} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6002 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
