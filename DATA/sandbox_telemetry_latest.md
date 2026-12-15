# sandbox_telemetry_parse — 2026-12-15 01:58:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2140844 lines=4704
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2090 |
| `process_role_sample` | 2090 |
| `store_fuse_start` | 516 |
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
| `chromeBrowserPssKb` | {'int': 2090} |
| `chromeGpuPssKb` | {'int': 2090} |
| `chromeOtherPssKb` | {'int': 2090} |
| `chromeProcesses` | {'int': 2090} |
| `chromeProfiles` | {'int': 2090} |
| `chromeRendererMaxPssKb` | {'int': 2090} |
| `chromeRendererPssKb` | {'int': 2090} |
| `chromeRenderers` | {'int': 2090} |
| `chromeTabs` | {'int': 2090} |
| `chromeTabsProbedProfiles` | {'int': 2090} |
| `chromeUtilityPssKb` | {'int': 2090} |
| `desktopPssKb` | {'int': 2090} |
| `hostPssKb` | {'int': 2090} |
| `kind` | {'str': 2090} |
| `memAvailableKb` | {'int': 2090} |
| `memTotalKb` | {'int': 2090} |
| `otherPssKb` | {'int': 2090} |
| `processes` | {'int': 2090} |
| `pssFallbackProcesses` | {'int': 2090} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2090} |
| `boundedLogPssKb` | {'int': 2090} |
| `boxNodeOtherPssKb` | {'int': 2090} |
| `cookiePersistPssKb` | {'int': 2090} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2090} |
| `execDaemonWindowProcesses` | {'int': 2090} |
| `execDaemonWindowPssKb` | {'int': 2090} |
| `kind` | {'str': 2090} |
| `playwrightServerPssKb` | {'int': 2090} |
| `playwrightWorkerPssKb` | {'int': 2090} |
| `sandHostPssKb` | {'int': 2090} |
| `sessionSyncPssKb` | {'int': 2090} |
| `supervisorPssKb` | {'int': 2090} |
| `uaGovernorPssKb` | {'int': 2090} |
| `unrecognizedNodeProcesses` | {'int': 2090} |
| `unrecognizedNodePssKb` | {'int': 2090} |
| `webBotAuthPssKb` | {'int': 2090} |
| `windowRouterPssKb` | {'int': 2090} |
| `xfcePanelPssKb` | {'int': 2090} |
| `xvfbPssKb` | {'int': 2090} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 516} |
| `kind` | {'str': 516} |
| `source` | {'str': 516} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2090 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
