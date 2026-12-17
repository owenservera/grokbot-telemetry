# sandbox_telemetry_parse — 2026-12-17 07:22:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4496646 lines=9779
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4384 |
| `process_role_sample` | 4384 |
| `store_fuse_start` | 1001 |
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
| `chromeBrowserPssKb` | {'int': 4384} |
| `chromeGpuPssKb` | {'int': 4384} |
| `chromeOtherPssKb` | {'int': 4384} |
| `chromeProcesses` | {'int': 4384} |
| `chromeProfiles` | {'int': 4384} |
| `chromeRendererMaxPssKb` | {'int': 4384} |
| `chromeRendererPssKb` | {'int': 4384} |
| `chromeRenderers` | {'int': 4384} |
| `chromeTabs` | {'int': 4384} |
| `chromeTabsProbedProfiles` | {'int': 4384} |
| `chromeUtilityPssKb` | {'int': 4384} |
| `desktopPssKb` | {'int': 4384} |
| `hostPssKb` | {'int': 4384} |
| `kind` | {'str': 4384} |
| `memAvailableKb` | {'int': 4384} |
| `memTotalKb` | {'int': 4384} |
| `otherPssKb` | {'int': 4384} |
| `processes` | {'int': 4384} |
| `pssFallbackProcesses` | {'int': 4384} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4384} |
| `boundedLogPssKb` | {'int': 4384} |
| `boxNodeOtherPssKb` | {'int': 4384} |
| `cookiePersistPssKb` | {'int': 4384} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4384} |
| `execDaemonWindowProcesses` | {'int': 4384} |
| `execDaemonWindowPssKb` | {'int': 4384} |
| `kind` | {'str': 4384} |
| `playwrightServerPssKb` | {'int': 4384} |
| `playwrightWorkerPssKb` | {'int': 4384} |
| `sandHostPssKb` | {'int': 4384} |
| `sessionSyncPssKb` | {'int': 4384} |
| `supervisorPssKb` | {'int': 4384} |
| `uaGovernorPssKb` | {'int': 4384} |
| `unrecognizedNodeProcesses` | {'int': 4384} |
| `unrecognizedNodePssKb` | {'int': 4384} |
| `webBotAuthPssKb` | {'int': 4384} |
| `windowRouterPssKb` | {'int': 4384} |
| `xfcePanelPssKb` | {'int': 4384} |
| `xvfbPssKb` | {'int': 4384} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1001} |
| `kind` | {'str': 1001} |
| `source` | {'str': 1001} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4384 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
