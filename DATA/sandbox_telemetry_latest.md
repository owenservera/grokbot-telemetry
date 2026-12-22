# sandbox_telemetry_parse — 2026-12-22 18:36:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7803436 lines=16928
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7613 |
| `process_role_sample` | 7613 |
| `store_fuse_start` | 1690 |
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
| `chromeBrowserPssKb` | {'int': 7613} |
| `chromeGpuPssKb` | {'int': 7613} |
| `chromeOtherPssKb` | {'int': 7613} |
| `chromeProcesses` | {'int': 7613} |
| `chromeProfiles` | {'int': 7613} |
| `chromeRendererMaxPssKb` | {'int': 7613} |
| `chromeRendererPssKb` | {'int': 7613} |
| `chromeRenderers` | {'int': 7613} |
| `chromeTabs` | {'int': 7613} |
| `chromeTabsProbedProfiles` | {'int': 7613} |
| `chromeUtilityPssKb` | {'int': 7613} |
| `desktopPssKb` | {'int': 7613} |
| `hostPssKb` | {'int': 7613} |
| `kind` | {'str': 7613} |
| `memAvailableKb` | {'int': 7613} |
| `memTotalKb` | {'int': 7613} |
| `otherPssKb` | {'int': 7613} |
| `processes` | {'int': 7613} |
| `pssFallbackProcesses` | {'int': 7613} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7613} |
| `boundedLogPssKb` | {'int': 7613} |
| `boxNodeOtherPssKb` | {'int': 7613} |
| `cookiePersistPssKb` | {'int': 7613} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7613} |
| `execDaemonWindowProcesses` | {'int': 7613} |
| `execDaemonWindowPssKb` | {'int': 7613} |
| `kind` | {'str': 7613} |
| `playwrightServerPssKb` | {'int': 7613} |
| `playwrightWorkerPssKb` | {'int': 7613} |
| `sandHostPssKb` | {'int': 7613} |
| `sessionSyncPssKb` | {'int': 7613} |
| `supervisorPssKb` | {'int': 7613} |
| `uaGovernorPssKb` | {'int': 7613} |
| `unrecognizedNodeProcesses` | {'int': 7613} |
| `unrecognizedNodePssKb` | {'int': 7613} |
| `webBotAuthPssKb` | {'int': 7613} |
| `windowRouterPssKb` | {'int': 7613} |
| `xfcePanelPssKb` | {'int': 7613} |
| `xvfbPssKb` | {'int': 7613} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1690} |
| `kind` | {'str': 1690} |
| `source` | {'str': 1690} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7613 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
