# sandbox_telemetry_parse — 2026-12-22 14:13:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7628396 lines=16546
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7443 |
| `process_role_sample` | 7443 |
| `store_fuse_start` | 1648 |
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
| `chromeBrowserPssKb` | {'int': 7443} |
| `chromeGpuPssKb` | {'int': 7443} |
| `chromeOtherPssKb` | {'int': 7443} |
| `chromeProcesses` | {'int': 7443} |
| `chromeProfiles` | {'int': 7443} |
| `chromeRendererMaxPssKb` | {'int': 7443} |
| `chromeRendererPssKb` | {'int': 7443} |
| `chromeRenderers` | {'int': 7443} |
| `chromeTabs` | {'int': 7443} |
| `chromeTabsProbedProfiles` | {'int': 7443} |
| `chromeUtilityPssKb` | {'int': 7443} |
| `desktopPssKb` | {'int': 7443} |
| `hostPssKb` | {'int': 7443} |
| `kind` | {'str': 7443} |
| `memAvailableKb` | {'int': 7443} |
| `memTotalKb` | {'int': 7443} |
| `otherPssKb` | {'int': 7443} |
| `processes` | {'int': 7443} |
| `pssFallbackProcesses` | {'int': 7443} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7443} |
| `boundedLogPssKb` | {'int': 7443} |
| `boxNodeOtherPssKb` | {'int': 7443} |
| `cookiePersistPssKb` | {'int': 7443} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7443} |
| `execDaemonWindowProcesses` | {'int': 7443} |
| `execDaemonWindowPssKb` | {'int': 7443} |
| `kind` | {'str': 7443} |
| `playwrightServerPssKb` | {'int': 7443} |
| `playwrightWorkerPssKb` | {'int': 7443} |
| `sandHostPssKb` | {'int': 7443} |
| `sessionSyncPssKb` | {'int': 7443} |
| `supervisorPssKb` | {'int': 7443} |
| `uaGovernorPssKb` | {'int': 7443} |
| `unrecognizedNodeProcesses` | {'int': 7443} |
| `unrecognizedNodePssKb` | {'int': 7443} |
| `webBotAuthPssKb` | {'int': 7443} |
| `windowRouterPssKb` | {'int': 7443} |
| `xfcePanelPssKb` | {'int': 7443} |
| `xvfbPssKb` | {'int': 7443} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1648} |
| `kind` | {'str': 1648} |
| `source` | {'str': 1648} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7443 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
