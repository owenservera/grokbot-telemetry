# sandbox_telemetry_parse — 2026-12-15 09:43:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2462914 lines=5408
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2403 |
| `process_role_sample` | 2403 |
| `store_fuse_start` | 594 |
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
| `chromeBrowserPssKb` | {'int': 2403} |
| `chromeGpuPssKb` | {'int': 2403} |
| `chromeOtherPssKb` | {'int': 2403} |
| `chromeProcesses` | {'int': 2403} |
| `chromeProfiles` | {'int': 2403} |
| `chromeRendererMaxPssKb` | {'int': 2403} |
| `chromeRendererPssKb` | {'int': 2403} |
| `chromeRenderers` | {'int': 2403} |
| `chromeTabs` | {'int': 2403} |
| `chromeTabsProbedProfiles` | {'int': 2403} |
| `chromeUtilityPssKb` | {'int': 2403} |
| `desktopPssKb` | {'int': 2403} |
| `hostPssKb` | {'int': 2403} |
| `kind` | {'str': 2403} |
| `memAvailableKb` | {'int': 2403} |
| `memTotalKb` | {'int': 2403} |
| `otherPssKb` | {'int': 2403} |
| `processes` | {'int': 2403} |
| `pssFallbackProcesses` | {'int': 2403} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2403} |
| `boundedLogPssKb` | {'int': 2403} |
| `boxNodeOtherPssKb` | {'int': 2403} |
| `cookiePersistPssKb` | {'int': 2403} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2403} |
| `execDaemonWindowProcesses` | {'int': 2403} |
| `execDaemonWindowPssKb` | {'int': 2403} |
| `kind` | {'str': 2403} |
| `playwrightServerPssKb` | {'int': 2403} |
| `playwrightWorkerPssKb` | {'int': 2403} |
| `sandHostPssKb` | {'int': 2403} |
| `sessionSyncPssKb` | {'int': 2403} |
| `supervisorPssKb` | {'int': 2403} |
| `uaGovernorPssKb` | {'int': 2403} |
| `unrecognizedNodeProcesses` | {'int': 2403} |
| `unrecognizedNodePssKb` | {'int': 2403} |
| `webBotAuthPssKb` | {'int': 2403} |
| `windowRouterPssKb` | {'int': 2403} |
| `xfcePanelPssKb` | {'int': 2403} |
| `xvfbPssKb` | {'int': 2403} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 594} |
| `kind` | {'str': 594} |
| `source` | {'str': 594} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2403 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
