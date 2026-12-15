# sandbox_telemetry_parse — 2026-12-15 18:44:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2858878 lines=6270
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2788 |
| `process_role_sample` | 2788 |
| `store_fuse_start` | 684 |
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
| `chromeBrowserPssKb` | {'int': 2788} |
| `chromeGpuPssKb` | {'int': 2788} |
| `chromeOtherPssKb` | {'int': 2788} |
| `chromeProcesses` | {'int': 2788} |
| `chromeProfiles` | {'int': 2788} |
| `chromeRendererMaxPssKb` | {'int': 2788} |
| `chromeRendererPssKb` | {'int': 2788} |
| `chromeRenderers` | {'int': 2788} |
| `chromeTabs` | {'int': 2788} |
| `chromeTabsProbedProfiles` | {'int': 2788} |
| `chromeUtilityPssKb` | {'int': 2788} |
| `desktopPssKb` | {'int': 2788} |
| `hostPssKb` | {'int': 2788} |
| `kind` | {'str': 2788} |
| `memAvailableKb` | {'int': 2788} |
| `memTotalKb` | {'int': 2788} |
| `otherPssKb` | {'int': 2788} |
| `processes` | {'int': 2788} |
| `pssFallbackProcesses` | {'int': 2788} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2788} |
| `boundedLogPssKb` | {'int': 2788} |
| `boxNodeOtherPssKb` | {'int': 2788} |
| `cookiePersistPssKb` | {'int': 2788} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2788} |
| `execDaemonWindowProcesses` | {'int': 2788} |
| `execDaemonWindowPssKb` | {'int': 2788} |
| `kind` | {'str': 2788} |
| `playwrightServerPssKb` | {'int': 2788} |
| `playwrightWorkerPssKb` | {'int': 2788} |
| `sandHostPssKb` | {'int': 2788} |
| `sessionSyncPssKb` | {'int': 2788} |
| `supervisorPssKb` | {'int': 2788} |
| `uaGovernorPssKb` | {'int': 2788} |
| `unrecognizedNodeProcesses` | {'int': 2788} |
| `unrecognizedNodePssKb` | {'int': 2788} |
| `webBotAuthPssKb` | {'int': 2788} |
| `windowRouterPssKb` | {'int': 2788} |
| `xfcePanelPssKb` | {'int': 2788} |
| `xvfbPssKb` | {'int': 2788} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 684} |
| `kind` | {'str': 684} |
| `source` | {'str': 684} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2788 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
