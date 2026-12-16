# sandbox_telemetry_parse — 2026-12-16 06:33:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3363666 lines=7362
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3279 |
| `process_role_sample` | 3279 |
| `store_fuse_start` | 794 |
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
| `chromeBrowserPssKb` | {'int': 3279} |
| `chromeGpuPssKb` | {'int': 3279} |
| `chromeOtherPssKb` | {'int': 3279} |
| `chromeProcesses` | {'int': 3279} |
| `chromeProfiles` | {'int': 3279} |
| `chromeRendererMaxPssKb` | {'int': 3279} |
| `chromeRendererPssKb` | {'int': 3279} |
| `chromeRenderers` | {'int': 3279} |
| `chromeTabs` | {'int': 3279} |
| `chromeTabsProbedProfiles` | {'int': 3279} |
| `chromeUtilityPssKb` | {'int': 3279} |
| `desktopPssKb` | {'int': 3279} |
| `hostPssKb` | {'int': 3279} |
| `kind` | {'str': 3279} |
| `memAvailableKb` | {'int': 3279} |
| `memTotalKb` | {'int': 3279} |
| `otherPssKb` | {'int': 3279} |
| `processes` | {'int': 3279} |
| `pssFallbackProcesses` | {'int': 3279} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3279} |
| `boundedLogPssKb` | {'int': 3279} |
| `boxNodeOtherPssKb` | {'int': 3279} |
| `cookiePersistPssKb` | {'int': 3279} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3279} |
| `execDaemonWindowProcesses` | {'int': 3279} |
| `execDaemonWindowPssKb` | {'int': 3279} |
| `kind` | {'str': 3279} |
| `playwrightServerPssKb` | {'int': 3279} |
| `playwrightWorkerPssKb` | {'int': 3279} |
| `sandHostPssKb` | {'int': 3279} |
| `sessionSyncPssKb` | {'int': 3279} |
| `supervisorPssKb` | {'int': 3279} |
| `uaGovernorPssKb` | {'int': 3279} |
| `unrecognizedNodeProcesses` | {'int': 3279} |
| `unrecognizedNodePssKb` | {'int': 3279} |
| `webBotAuthPssKb` | {'int': 3279} |
| `windowRouterPssKb` | {'int': 3279} |
| `xfcePanelPssKb` | {'int': 3279} |
| `xvfbPssKb` | {'int': 3279} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 794} |
| `kind` | {'str': 794} |
| `source` | {'str': 794} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3279 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
