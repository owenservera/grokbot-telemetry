# sandbox_telemetry_parse — 2026-12-15 11:02:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2521544 lines=5536
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2460 |
| `process_role_sample` | 2460 |
| `store_fuse_start` | 608 |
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
| `chromeBrowserPssKb` | {'int': 2460} |
| `chromeGpuPssKb` | {'int': 2460} |
| `chromeOtherPssKb` | {'int': 2460} |
| `chromeProcesses` | {'int': 2460} |
| `chromeProfiles` | {'int': 2460} |
| `chromeRendererMaxPssKb` | {'int': 2460} |
| `chromeRendererPssKb` | {'int': 2460} |
| `chromeRenderers` | {'int': 2460} |
| `chromeTabs` | {'int': 2460} |
| `chromeTabsProbedProfiles` | {'int': 2460} |
| `chromeUtilityPssKb` | {'int': 2460} |
| `desktopPssKb` | {'int': 2460} |
| `hostPssKb` | {'int': 2460} |
| `kind` | {'str': 2460} |
| `memAvailableKb` | {'int': 2460} |
| `memTotalKb` | {'int': 2460} |
| `otherPssKb` | {'int': 2460} |
| `processes` | {'int': 2460} |
| `pssFallbackProcesses` | {'int': 2460} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2460} |
| `boundedLogPssKb` | {'int': 2460} |
| `boxNodeOtherPssKb` | {'int': 2460} |
| `cookiePersistPssKb` | {'int': 2460} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2460} |
| `execDaemonWindowProcesses` | {'int': 2460} |
| `execDaemonWindowPssKb` | {'int': 2460} |
| `kind` | {'str': 2460} |
| `playwrightServerPssKb` | {'int': 2460} |
| `playwrightWorkerPssKb` | {'int': 2460} |
| `sandHostPssKb` | {'int': 2460} |
| `sessionSyncPssKb` | {'int': 2460} |
| `supervisorPssKb` | {'int': 2460} |
| `uaGovernorPssKb` | {'int': 2460} |
| `unrecognizedNodeProcesses` | {'int': 2460} |
| `unrecognizedNodePssKb` | {'int': 2460} |
| `webBotAuthPssKb` | {'int': 2460} |
| `windowRouterPssKb` | {'int': 2460} |
| `xfcePanelPssKb` | {'int': 2460} |
| `xvfbPssKb` | {'int': 2460} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 608} |
| `kind` | {'str': 608} |
| `source` | {'str': 608} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2460 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
