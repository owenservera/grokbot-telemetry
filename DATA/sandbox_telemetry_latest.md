# sandbox_telemetry_parse — 2026-12-17 22:00:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5166770 lines=11218
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5037 |
| `process_role_sample` | 5037 |
| `store_fuse_start` | 1134 |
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
| `chromeBrowserPssKb` | {'int': 5037} |
| `chromeGpuPssKb` | {'int': 5037} |
| `chromeOtherPssKb` | {'int': 5037} |
| `chromeProcesses` | {'int': 5037} |
| `chromeProfiles` | {'int': 5037} |
| `chromeRendererMaxPssKb` | {'int': 5037} |
| `chromeRendererPssKb` | {'int': 5037} |
| `chromeRenderers` | {'int': 5037} |
| `chromeTabs` | {'int': 5037} |
| `chromeTabsProbedProfiles` | {'int': 5037} |
| `chromeUtilityPssKb` | {'int': 5037} |
| `desktopPssKb` | {'int': 5037} |
| `hostPssKb` | {'int': 5037} |
| `kind` | {'str': 5037} |
| `memAvailableKb` | {'int': 5037} |
| `memTotalKb` | {'int': 5037} |
| `otherPssKb` | {'int': 5037} |
| `processes` | {'int': 5037} |
| `pssFallbackProcesses` | {'int': 5037} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5037} |
| `boundedLogPssKb` | {'int': 5037} |
| `boxNodeOtherPssKb` | {'int': 5037} |
| `cookiePersistPssKb` | {'int': 5037} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5037} |
| `execDaemonWindowProcesses` | {'int': 5037} |
| `execDaemonWindowPssKb` | {'int': 5037} |
| `kind` | {'str': 5037} |
| `playwrightServerPssKb` | {'int': 5037} |
| `playwrightWorkerPssKb` | {'int': 5037} |
| `sandHostPssKb` | {'int': 5037} |
| `sessionSyncPssKb` | {'int': 5037} |
| `supervisorPssKb` | {'int': 5037} |
| `uaGovernorPssKb` | {'int': 5037} |
| `unrecognizedNodeProcesses` | {'int': 5037} |
| `unrecognizedNodePssKb` | {'int': 5037} |
| `webBotAuthPssKb` | {'int': 5037} |
| `windowRouterPssKb` | {'int': 5037} |
| `xfcePanelPssKb` | {'int': 5037} |
| `xvfbPssKb` | {'int': 5037} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1134} |
| `kind` | {'str': 1134} |
| `source` | {'str': 1134} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5037 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
