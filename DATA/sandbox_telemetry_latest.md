# sandbox_telemetry_parse — 2026-12-16 16:03:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3787976 lines=8265
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3693 |
| `process_role_sample` | 3693 |
| `store_fuse_start` | 869 |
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
| `chromeBrowserPssKb` | {'int': 3693} |
| `chromeGpuPssKb` | {'int': 3693} |
| `chromeOtherPssKb` | {'int': 3693} |
| `chromeProcesses` | {'int': 3693} |
| `chromeProfiles` | {'int': 3693} |
| `chromeRendererMaxPssKb` | {'int': 3693} |
| `chromeRendererPssKb` | {'int': 3693} |
| `chromeRenderers` | {'int': 3693} |
| `chromeTabs` | {'int': 3693} |
| `chromeTabsProbedProfiles` | {'int': 3693} |
| `chromeUtilityPssKb` | {'int': 3693} |
| `desktopPssKb` | {'int': 3693} |
| `hostPssKb` | {'int': 3693} |
| `kind` | {'str': 3693} |
| `memAvailableKb` | {'int': 3693} |
| `memTotalKb` | {'int': 3693} |
| `otherPssKb` | {'int': 3693} |
| `processes` | {'int': 3693} |
| `pssFallbackProcesses` | {'int': 3693} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3693} |
| `boundedLogPssKb` | {'int': 3693} |
| `boxNodeOtherPssKb` | {'int': 3693} |
| `cookiePersistPssKb` | {'int': 3693} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3693} |
| `execDaemonWindowProcesses` | {'int': 3693} |
| `execDaemonWindowPssKb` | {'int': 3693} |
| `kind` | {'str': 3693} |
| `playwrightServerPssKb` | {'int': 3693} |
| `playwrightWorkerPssKb` | {'int': 3693} |
| `sandHostPssKb` | {'int': 3693} |
| `sessionSyncPssKb` | {'int': 3693} |
| `supervisorPssKb` | {'int': 3693} |
| `uaGovernorPssKb` | {'int': 3693} |
| `unrecognizedNodeProcesses` | {'int': 3693} |
| `unrecognizedNodePssKb` | {'int': 3693} |
| `webBotAuthPssKb` | {'int': 3693} |
| `windowRouterPssKb` | {'int': 3693} |
| `xfcePanelPssKb` | {'int': 3693} |
| `xvfbPssKb` | {'int': 3693} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 869} |
| `kind` | {'str': 869} |
| `source` | {'str': 869} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3693 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
