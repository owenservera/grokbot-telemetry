# sandbox_telemetry_parse — 2026-12-16 04:03:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3263683 lines=7143
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3182 |
| `process_role_sample` | 3182 |
| `store_fuse_start` | 769 |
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
| `chromeBrowserPssKb` | {'int': 3182} |
| `chromeGpuPssKb` | {'int': 3182} |
| `chromeOtherPssKb` | {'int': 3182} |
| `chromeProcesses` | {'int': 3182} |
| `chromeProfiles` | {'int': 3182} |
| `chromeRendererMaxPssKb` | {'int': 3182} |
| `chromeRendererPssKb` | {'int': 3182} |
| `chromeRenderers` | {'int': 3182} |
| `chromeTabs` | {'int': 3182} |
| `chromeTabsProbedProfiles` | {'int': 3182} |
| `chromeUtilityPssKb` | {'int': 3182} |
| `desktopPssKb` | {'int': 3182} |
| `hostPssKb` | {'int': 3182} |
| `kind` | {'str': 3182} |
| `memAvailableKb` | {'int': 3182} |
| `memTotalKb` | {'int': 3182} |
| `otherPssKb` | {'int': 3182} |
| `processes` | {'int': 3182} |
| `pssFallbackProcesses` | {'int': 3182} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3182} |
| `boundedLogPssKb` | {'int': 3182} |
| `boxNodeOtherPssKb` | {'int': 3182} |
| `cookiePersistPssKb` | {'int': 3182} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3182} |
| `execDaemonWindowProcesses` | {'int': 3182} |
| `execDaemonWindowPssKb` | {'int': 3182} |
| `kind` | {'str': 3182} |
| `playwrightServerPssKb` | {'int': 3182} |
| `playwrightWorkerPssKb` | {'int': 3182} |
| `sandHostPssKb` | {'int': 3182} |
| `sessionSyncPssKb` | {'int': 3182} |
| `supervisorPssKb` | {'int': 3182} |
| `uaGovernorPssKb` | {'int': 3182} |
| `unrecognizedNodeProcesses` | {'int': 3182} |
| `unrecognizedNodePssKb` | {'int': 3182} |
| `webBotAuthPssKb` | {'int': 3182} |
| `windowRouterPssKb` | {'int': 3182} |
| `xfcePanelPssKb` | {'int': 3182} |
| `xvfbPssKb` | {'int': 3182} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 769} |
| `kind` | {'str': 769} |
| `source` | {'str': 769} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3182 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
