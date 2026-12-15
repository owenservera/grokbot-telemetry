# sandbox_telemetry_parse — 2026-12-15 21:03:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2961342 lines=6488
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2888 |
| `process_role_sample` | 2888 |
| `store_fuse_start` | 702 |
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
| `chromeBrowserPssKb` | {'int': 2888} |
| `chromeGpuPssKb` | {'int': 2888} |
| `chromeOtherPssKb` | {'int': 2888} |
| `chromeProcesses` | {'int': 2888} |
| `chromeProfiles` | {'int': 2888} |
| `chromeRendererMaxPssKb` | {'int': 2888} |
| `chromeRendererPssKb` | {'int': 2888} |
| `chromeRenderers` | {'int': 2888} |
| `chromeTabs` | {'int': 2888} |
| `chromeTabsProbedProfiles` | {'int': 2888} |
| `chromeUtilityPssKb` | {'int': 2888} |
| `desktopPssKb` | {'int': 2888} |
| `hostPssKb` | {'int': 2888} |
| `kind` | {'str': 2888} |
| `memAvailableKb` | {'int': 2888} |
| `memTotalKb` | {'int': 2888} |
| `otherPssKb` | {'int': 2888} |
| `processes` | {'int': 2888} |
| `pssFallbackProcesses` | {'int': 2888} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2888} |
| `boundedLogPssKb` | {'int': 2888} |
| `boxNodeOtherPssKb` | {'int': 2888} |
| `cookiePersistPssKb` | {'int': 2888} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2888} |
| `execDaemonWindowProcesses` | {'int': 2888} |
| `execDaemonWindowPssKb` | {'int': 2888} |
| `kind` | {'str': 2888} |
| `playwrightServerPssKb` | {'int': 2888} |
| `playwrightWorkerPssKb` | {'int': 2888} |
| `sandHostPssKb` | {'int': 2888} |
| `sessionSyncPssKb` | {'int': 2888} |
| `supervisorPssKb` | {'int': 2888} |
| `uaGovernorPssKb` | {'int': 2888} |
| `unrecognizedNodeProcesses` | {'int': 2888} |
| `unrecognizedNodePssKb` | {'int': 2888} |
| `webBotAuthPssKb` | {'int': 2888} |
| `windowRouterPssKb` | {'int': 2888} |
| `xfcePanelPssKb` | {'int': 2888} |
| `xvfbPssKb` | {'int': 2888} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 702} |
| `kind` | {'str': 702} |
| `source` | {'str': 702} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2888 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
