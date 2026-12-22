# sandbox_telemetry_parse — 2026-12-22 15:44:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7686141 lines=16673
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7499 |
| `process_role_sample` | 7499 |
| `store_fuse_start` | 1663 |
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
| `chromeBrowserPssKb` | {'int': 7499} |
| `chromeGpuPssKb` | {'int': 7499} |
| `chromeOtherPssKb` | {'int': 7499} |
| `chromeProcesses` | {'int': 7499} |
| `chromeProfiles` | {'int': 7499} |
| `chromeRendererMaxPssKb` | {'int': 7499} |
| `chromeRendererPssKb` | {'int': 7499} |
| `chromeRenderers` | {'int': 7499} |
| `chromeTabs` | {'int': 7499} |
| `chromeTabsProbedProfiles` | {'int': 7499} |
| `chromeUtilityPssKb` | {'int': 7499} |
| `desktopPssKb` | {'int': 7499} |
| `hostPssKb` | {'int': 7499} |
| `kind` | {'str': 7499} |
| `memAvailableKb` | {'int': 7499} |
| `memTotalKb` | {'int': 7499} |
| `otherPssKb` | {'int': 7499} |
| `processes` | {'int': 7499} |
| `pssFallbackProcesses` | {'int': 7499} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7499} |
| `boundedLogPssKb` | {'int': 7499} |
| `boxNodeOtherPssKb` | {'int': 7499} |
| `cookiePersistPssKb` | {'int': 7499} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7499} |
| `execDaemonWindowProcesses` | {'int': 7499} |
| `execDaemonWindowPssKb` | {'int': 7499} |
| `kind` | {'str': 7499} |
| `playwrightServerPssKb` | {'int': 7499} |
| `playwrightWorkerPssKb` | {'int': 7499} |
| `sandHostPssKb` | {'int': 7499} |
| `sessionSyncPssKb` | {'int': 7499} |
| `supervisorPssKb` | {'int': 7499} |
| `uaGovernorPssKb` | {'int': 7499} |
| `unrecognizedNodeProcesses` | {'int': 7499} |
| `unrecognizedNodePssKb` | {'int': 7499} |
| `webBotAuthPssKb` | {'int': 7499} |
| `windowRouterPssKb` | {'int': 7499} |
| `xfcePanelPssKb` | {'int': 7499} |
| `xvfbPssKb` | {'int': 7499} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1663} |
| `kind` | {'str': 1663} |
| `source` | {'str': 1663} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7499 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
