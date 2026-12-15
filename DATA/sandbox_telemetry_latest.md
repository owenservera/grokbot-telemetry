# sandbox_telemetry_parse — 2026-12-15 08:09:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2402115 lines=5274
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2344 |
| `process_role_sample` | 2344 |
| `store_fuse_start` | 578 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 2344} |
| `chromeGpuPssKb` | {'int': 2344} |
| `chromeOtherPssKb` | {'int': 2344} |
| `chromeProcesses` | {'int': 2344} |
| `chromeProfiles` | {'int': 2344} |
| `chromeRendererMaxPssKb` | {'int': 2344} |
| `chromeRendererPssKb` | {'int': 2344} |
| `chromeRenderers` | {'int': 2344} |
| `chromeTabs` | {'int': 2344} |
| `chromeTabsProbedProfiles` | {'int': 2344} |
| `chromeUtilityPssKb` | {'int': 2344} |
| `desktopPssKb` | {'int': 2344} |
| `hostPssKb` | {'int': 2344} |
| `kind` | {'str': 2344} |
| `memAvailableKb` | {'int': 2344} |
| `memTotalKb` | {'int': 2344} |
| `otherPssKb` | {'int': 2344} |
| `processes` | {'int': 2344} |
| `pssFallbackProcesses` | {'int': 2344} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2344} |
| `boundedLogPssKb` | {'int': 2344} |
| `boxNodeOtherPssKb` | {'int': 2344} |
| `cookiePersistPssKb` | {'int': 2344} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2344} |
| `execDaemonWindowProcesses` | {'int': 2344} |
| `execDaemonWindowPssKb` | {'int': 2344} |
| `kind` | {'str': 2344} |
| `playwrightServerPssKb` | {'int': 2344} |
| `playwrightWorkerPssKb` | {'int': 2344} |
| `sandHostPssKb` | {'int': 2344} |
| `sessionSyncPssKb` | {'int': 2344} |
| `supervisorPssKb` | {'int': 2344} |
| `uaGovernorPssKb` | {'int': 2344} |
| `unrecognizedNodeProcesses` | {'int': 2344} |
| `unrecognizedNodePssKb` | {'int': 2344} |
| `webBotAuthPssKb` | {'int': 2344} |
| `windowRouterPssKb` | {'int': 2344} |
| `xfcePanelPssKb` | {'int': 2344} |
| `xvfbPssKb` | {'int': 2344} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 578} |
| `kind` | {'str': 578} |
| `source` | {'str': 578} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2344 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
