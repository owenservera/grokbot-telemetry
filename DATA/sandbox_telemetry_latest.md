# sandbox_telemetry_parse — 2026-12-16 18:52:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3916834 lines=8536
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3819 |
| `process_role_sample` | 3819 |
| `store_fuse_start` | 888 |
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
| `chromeBrowserPssKb` | {'int': 3819} |
| `chromeGpuPssKb` | {'int': 3819} |
| `chromeOtherPssKb` | {'int': 3819} |
| `chromeProcesses` | {'int': 3819} |
| `chromeProfiles` | {'int': 3819} |
| `chromeRendererMaxPssKb` | {'int': 3819} |
| `chromeRendererPssKb` | {'int': 3819} |
| `chromeRenderers` | {'int': 3819} |
| `chromeTabs` | {'int': 3819} |
| `chromeTabsProbedProfiles` | {'int': 3819} |
| `chromeUtilityPssKb` | {'int': 3819} |
| `desktopPssKb` | {'int': 3819} |
| `hostPssKb` | {'int': 3819} |
| `kind` | {'str': 3819} |
| `memAvailableKb` | {'int': 3819} |
| `memTotalKb` | {'int': 3819} |
| `otherPssKb` | {'int': 3819} |
| `processes` | {'int': 3819} |
| `pssFallbackProcesses` | {'int': 3819} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3819} |
| `boundedLogPssKb` | {'int': 3819} |
| `boxNodeOtherPssKb` | {'int': 3819} |
| `cookiePersistPssKb` | {'int': 3819} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3819} |
| `execDaemonWindowProcesses` | {'int': 3819} |
| `execDaemonWindowPssKb` | {'int': 3819} |
| `kind` | {'str': 3819} |
| `playwrightServerPssKb` | {'int': 3819} |
| `playwrightWorkerPssKb` | {'int': 3819} |
| `sandHostPssKb` | {'int': 3819} |
| `sessionSyncPssKb` | {'int': 3819} |
| `supervisorPssKb` | {'int': 3819} |
| `uaGovernorPssKb` | {'int': 3819} |
| `unrecognizedNodeProcesses` | {'int': 3819} |
| `unrecognizedNodePssKb` | {'int': 3819} |
| `webBotAuthPssKb` | {'int': 3819} |
| `windowRouterPssKb` | {'int': 3819} |
| `xfcePanelPssKb` | {'int': 3819} |
| `xvfbPssKb` | {'int': 3819} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 888} |
| `kind` | {'str': 888} |
| `source` | {'str': 888} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3819 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
