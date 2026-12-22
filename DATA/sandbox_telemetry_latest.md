# sandbox_telemetry_parse — 2026-12-22 20:33:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7885635 lines=17105
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7693 |
| `process_role_sample` | 7693 |
| `store_fuse_start` | 1707 |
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
| `chromeBrowserPssKb` | {'int': 7693} |
| `chromeGpuPssKb` | {'int': 7693} |
| `chromeOtherPssKb` | {'int': 7693} |
| `chromeProcesses` | {'int': 7693} |
| `chromeProfiles` | {'int': 7693} |
| `chromeRendererMaxPssKb` | {'int': 7693} |
| `chromeRendererPssKb` | {'int': 7693} |
| `chromeRenderers` | {'int': 7693} |
| `chromeTabs` | {'int': 7693} |
| `chromeTabsProbedProfiles` | {'int': 7693} |
| `chromeUtilityPssKb` | {'int': 7693} |
| `desktopPssKb` | {'int': 7693} |
| `hostPssKb` | {'int': 7693} |
| `kind` | {'str': 7693} |
| `memAvailableKb` | {'int': 7693} |
| `memTotalKb` | {'int': 7693} |
| `otherPssKb` | {'int': 7693} |
| `processes` | {'int': 7693} |
| `pssFallbackProcesses` | {'int': 7693} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7693} |
| `boundedLogPssKb` | {'int': 7693} |
| `boxNodeOtherPssKb` | {'int': 7693} |
| `cookiePersistPssKb` | {'int': 7693} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7693} |
| `execDaemonWindowProcesses` | {'int': 7693} |
| `execDaemonWindowPssKb` | {'int': 7693} |
| `kind` | {'str': 7693} |
| `playwrightServerPssKb` | {'int': 7693} |
| `playwrightWorkerPssKb` | {'int': 7693} |
| `sandHostPssKb` | {'int': 7693} |
| `sessionSyncPssKb` | {'int': 7693} |
| `supervisorPssKb` | {'int': 7693} |
| `uaGovernorPssKb` | {'int': 7693} |
| `unrecognizedNodeProcesses` | {'int': 7693} |
| `unrecognizedNodePssKb` | {'int': 7693} |
| `webBotAuthPssKb` | {'int': 7693} |
| `windowRouterPssKb` | {'int': 7693} |
| `xfcePanelPssKb` | {'int': 7693} |
| `xvfbPssKb` | {'int': 7693} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1707} |
| `kind` | {'str': 1707} |
| `source` | {'str': 1707} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7693 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
