# sandbox_telemetry_parse — 2026-12-16 14:37:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3720487 lines=8123
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3627 |
| `process_role_sample` | 3627 |
| `store_fuse_start` | 859 |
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
| `chromeBrowserPssKb` | {'int': 3627} |
| `chromeGpuPssKb` | {'int': 3627} |
| `chromeOtherPssKb` | {'int': 3627} |
| `chromeProcesses` | {'int': 3627} |
| `chromeProfiles` | {'int': 3627} |
| `chromeRendererMaxPssKb` | {'int': 3627} |
| `chromeRendererPssKb` | {'int': 3627} |
| `chromeRenderers` | {'int': 3627} |
| `chromeTabs` | {'int': 3627} |
| `chromeTabsProbedProfiles` | {'int': 3627} |
| `chromeUtilityPssKb` | {'int': 3627} |
| `desktopPssKb` | {'int': 3627} |
| `hostPssKb` | {'int': 3627} |
| `kind` | {'str': 3627} |
| `memAvailableKb` | {'int': 3627} |
| `memTotalKb` | {'int': 3627} |
| `otherPssKb` | {'int': 3627} |
| `processes` | {'int': 3627} |
| `pssFallbackProcesses` | {'int': 3627} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3627} |
| `boundedLogPssKb` | {'int': 3627} |
| `boxNodeOtherPssKb` | {'int': 3627} |
| `cookiePersistPssKb` | {'int': 3627} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3627} |
| `execDaemonWindowProcesses` | {'int': 3627} |
| `execDaemonWindowPssKb` | {'int': 3627} |
| `kind` | {'str': 3627} |
| `playwrightServerPssKb` | {'int': 3627} |
| `playwrightWorkerPssKb` | {'int': 3627} |
| `sandHostPssKb` | {'int': 3627} |
| `sessionSyncPssKb` | {'int': 3627} |
| `supervisorPssKb` | {'int': 3627} |
| `uaGovernorPssKb` | {'int': 3627} |
| `unrecognizedNodeProcesses` | {'int': 3627} |
| `unrecognizedNodePssKb` | {'int': 3627} |
| `webBotAuthPssKb` | {'int': 3627} |
| `windowRouterPssKb` | {'int': 3627} |
| `xfcePanelPssKb` | {'int': 3627} |
| `xvfbPssKb` | {'int': 3627} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 859} |
| `kind` | {'str': 859} |
| `source` | {'str': 859} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3627 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
