# sandbox_telemetry_parse — 2026-12-19 02:08:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6365096 lines=13810
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6209 |
| `process_role_sample` | 6209 |
| `store_fuse_start` | 1382 |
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
| `chromeBrowserPssKb` | {'int': 6209} |
| `chromeGpuPssKb` | {'int': 6209} |
| `chromeOtherPssKb` | {'int': 6209} |
| `chromeProcesses` | {'int': 6209} |
| `chromeProfiles` | {'int': 6209} |
| `chromeRendererMaxPssKb` | {'int': 6209} |
| `chromeRendererPssKb` | {'int': 6209} |
| `chromeRenderers` | {'int': 6209} |
| `chromeTabs` | {'int': 6209} |
| `chromeTabsProbedProfiles` | {'int': 6209} |
| `chromeUtilityPssKb` | {'int': 6209} |
| `desktopPssKb` | {'int': 6209} |
| `hostPssKb` | {'int': 6209} |
| `kind` | {'str': 6209} |
| `memAvailableKb` | {'int': 6209} |
| `memTotalKb` | {'int': 6209} |
| `otherPssKb` | {'int': 6209} |
| `processes` | {'int': 6209} |
| `pssFallbackProcesses` | {'int': 6209} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6209} |
| `boundedLogPssKb` | {'int': 6209} |
| `boxNodeOtherPssKb` | {'int': 6209} |
| `cookiePersistPssKb` | {'int': 6209} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6209} |
| `execDaemonWindowProcesses` | {'int': 6209} |
| `execDaemonWindowPssKb` | {'int': 6209} |
| `kind` | {'str': 6209} |
| `playwrightServerPssKb` | {'int': 6209} |
| `playwrightWorkerPssKb` | {'int': 6209} |
| `sandHostPssKb` | {'int': 6209} |
| `sessionSyncPssKb` | {'int': 6209} |
| `supervisorPssKb` | {'int': 6209} |
| `uaGovernorPssKb` | {'int': 6209} |
| `unrecognizedNodeProcesses` | {'int': 6209} |
| `unrecognizedNodePssKb` | {'int': 6209} |
| `webBotAuthPssKb` | {'int': 6209} |
| `windowRouterPssKb` | {'int': 6209} |
| `xfcePanelPssKb` | {'int': 6209} |
| `xvfbPssKb` | {'int': 6209} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1382} |
| `kind` | {'str': 1382} |
| `source` | {'str': 1382} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6209 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
