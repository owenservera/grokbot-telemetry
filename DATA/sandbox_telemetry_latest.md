# sandbox_telemetry_parse — 2026-12-15 12:41:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2594619 lines=5696
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2531 |
| `process_role_sample` | 2531 |
| `store_fuse_start` | 626 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 2531} |
| `chromeGpuPssKb` | {'int': 2531} |
| `chromeOtherPssKb` | {'int': 2531} |
| `chromeProcesses` | {'int': 2531} |
| `chromeProfiles` | {'int': 2531} |
| `chromeRendererMaxPssKb` | {'int': 2531} |
| `chromeRendererPssKb` | {'int': 2531} |
| `chromeRenderers` | {'int': 2531} |
| `chromeTabs` | {'int': 2531} |
| `chromeTabsProbedProfiles` | {'int': 2531} |
| `chromeUtilityPssKb` | {'int': 2531} |
| `desktopPssKb` | {'int': 2531} |
| `hostPssKb` | {'int': 2531} |
| `kind` | {'str': 2531} |
| `memAvailableKb` | {'int': 2531} |
| `memTotalKb` | {'int': 2531} |
| `otherPssKb` | {'int': 2531} |
| `processes` | {'int': 2531} |
| `pssFallbackProcesses` | {'int': 2531} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2531} |
| `boundedLogPssKb` | {'int': 2531} |
| `boxNodeOtherPssKb` | {'int': 2531} |
| `cookiePersistPssKb` | {'int': 2531} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2531} |
| `execDaemonWindowProcesses` | {'int': 2531} |
| `execDaemonWindowPssKb` | {'int': 2531} |
| `kind` | {'str': 2531} |
| `playwrightServerPssKb` | {'int': 2531} |
| `playwrightWorkerPssKb` | {'int': 2531} |
| `sandHostPssKb` | {'int': 2531} |
| `sessionSyncPssKb` | {'int': 2531} |
| `supervisorPssKb` | {'int': 2531} |
| `uaGovernorPssKb` | {'int': 2531} |
| `unrecognizedNodeProcesses` | {'int': 2531} |
| `unrecognizedNodePssKb` | {'int': 2531} |
| `webBotAuthPssKb` | {'int': 2531} |
| `windowRouterPssKb` | {'int': 2531} |
| `xfcePanelPssKb` | {'int': 2531} |
| `xvfbPssKb` | {'int': 2531} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 626} |
| `kind` | {'str': 626} |
| `source` | {'str': 626} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2531 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
