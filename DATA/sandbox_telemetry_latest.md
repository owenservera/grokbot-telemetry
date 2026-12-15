# sandbox_telemetry_parse — 2026-12-15 10:52:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2513389 lines=5519
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2452 |
| `process_role_sample` | 2452 |
| `store_fuse_start` | 607 |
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
| `chromeBrowserPssKb` | {'int': 2452} |
| `chromeGpuPssKb` | {'int': 2452} |
| `chromeOtherPssKb` | {'int': 2452} |
| `chromeProcesses` | {'int': 2452} |
| `chromeProfiles` | {'int': 2452} |
| `chromeRendererMaxPssKb` | {'int': 2452} |
| `chromeRendererPssKb` | {'int': 2452} |
| `chromeRenderers` | {'int': 2452} |
| `chromeTabs` | {'int': 2452} |
| `chromeTabsProbedProfiles` | {'int': 2452} |
| `chromeUtilityPssKb` | {'int': 2452} |
| `desktopPssKb` | {'int': 2452} |
| `hostPssKb` | {'int': 2452} |
| `kind` | {'str': 2452} |
| `memAvailableKb` | {'int': 2452} |
| `memTotalKb` | {'int': 2452} |
| `otherPssKb` | {'int': 2452} |
| `processes` | {'int': 2452} |
| `pssFallbackProcesses` | {'int': 2452} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2452} |
| `boundedLogPssKb` | {'int': 2452} |
| `boxNodeOtherPssKb` | {'int': 2452} |
| `cookiePersistPssKb` | {'int': 2452} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2452} |
| `execDaemonWindowProcesses` | {'int': 2452} |
| `execDaemonWindowPssKb` | {'int': 2452} |
| `kind` | {'str': 2452} |
| `playwrightServerPssKb` | {'int': 2452} |
| `playwrightWorkerPssKb` | {'int': 2452} |
| `sandHostPssKb` | {'int': 2452} |
| `sessionSyncPssKb` | {'int': 2452} |
| `supervisorPssKb` | {'int': 2452} |
| `uaGovernorPssKb` | {'int': 2452} |
| `unrecognizedNodeProcesses` | {'int': 2452} |
| `unrecognizedNodePssKb` | {'int': 2452} |
| `webBotAuthPssKb` | {'int': 2452} |
| `windowRouterPssKb` | {'int': 2452} |
| `xfcePanelPssKb` | {'int': 2452} |
| `xvfbPssKb` | {'int': 2452} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 607} |
| `kind` | {'str': 607} |
| `source` | {'str': 607} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2452 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
