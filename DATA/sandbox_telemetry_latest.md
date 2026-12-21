# sandbox_telemetry_parse — 2026-12-21 15:18:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6660984 lines=14452
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6498 |
| `process_role_sample` | 6498 |
| `store_fuse_start` | 1444 |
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
| `chromeBrowserPssKb` | {'int': 6498} |
| `chromeGpuPssKb` | {'int': 6498} |
| `chromeOtherPssKb` | {'int': 6498} |
| `chromeProcesses` | {'int': 6498} |
| `chromeProfiles` | {'int': 6498} |
| `chromeRendererMaxPssKb` | {'int': 6498} |
| `chromeRendererPssKb` | {'int': 6498} |
| `chromeRenderers` | {'int': 6498} |
| `chromeTabs` | {'int': 6498} |
| `chromeTabsProbedProfiles` | {'int': 6498} |
| `chromeUtilityPssKb` | {'int': 6498} |
| `desktopPssKb` | {'int': 6498} |
| `hostPssKb` | {'int': 6498} |
| `kind` | {'str': 6498} |
| `memAvailableKb` | {'int': 6498} |
| `memTotalKb` | {'int': 6498} |
| `otherPssKb` | {'int': 6498} |
| `processes` | {'int': 6498} |
| `pssFallbackProcesses` | {'int': 6498} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6498} |
| `boundedLogPssKb` | {'int': 6498} |
| `boxNodeOtherPssKb` | {'int': 6498} |
| `cookiePersistPssKb` | {'int': 6498} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6498} |
| `execDaemonWindowProcesses` | {'int': 6498} |
| `execDaemonWindowPssKb` | {'int': 6498} |
| `kind` | {'str': 6498} |
| `playwrightServerPssKb` | {'int': 6498} |
| `playwrightWorkerPssKb` | {'int': 6498} |
| `sandHostPssKb` | {'int': 6498} |
| `sessionSyncPssKb` | {'int': 6498} |
| `supervisorPssKb` | {'int': 6498} |
| `uaGovernorPssKb` | {'int': 6498} |
| `unrecognizedNodeProcesses` | {'int': 6498} |
| `unrecognizedNodePssKb` | {'int': 6498} |
| `webBotAuthPssKb` | {'int': 6498} |
| `windowRouterPssKb` | {'int': 6498} |
| `xfcePanelPssKb` | {'int': 6498} |
| `xvfbPssKb` | {'int': 6498} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1444} |
| `kind` | {'str': 1444} |
| `source` | {'str': 1444} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6498 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
