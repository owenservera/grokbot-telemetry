# sandbox_telemetry_parse — 2026-12-14 21:48:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1949542 lines=4298
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1903 |
| `process_role_sample` | 1903 |
| `store_fuse_start` | 484 |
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
| `chromeBrowserPssKb` | {'int': 1903} |
| `chromeGpuPssKb` | {'int': 1903} |
| `chromeOtherPssKb` | {'int': 1903} |
| `chromeProcesses` | {'int': 1903} |
| `chromeProfiles` | {'int': 1903} |
| `chromeRendererMaxPssKb` | {'int': 1903} |
| `chromeRendererPssKb` | {'int': 1903} |
| `chromeRenderers` | {'int': 1903} |
| `chromeTabs` | {'int': 1903} |
| `chromeTabsProbedProfiles` | {'int': 1903} |
| `chromeUtilityPssKb` | {'int': 1903} |
| `desktopPssKb` | {'int': 1903} |
| `hostPssKb` | {'int': 1903} |
| `kind` | {'str': 1903} |
| `memAvailableKb` | {'int': 1903} |
| `memTotalKb` | {'int': 1903} |
| `otherPssKb` | {'int': 1903} |
| `processes` | {'int': 1903} |
| `pssFallbackProcesses` | {'int': 1903} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1903} |
| `boundedLogPssKb` | {'int': 1903} |
| `boxNodeOtherPssKb` | {'int': 1903} |
| `cookiePersistPssKb` | {'int': 1903} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1903} |
| `execDaemonWindowProcesses` | {'int': 1903} |
| `execDaemonWindowPssKb` | {'int': 1903} |
| `kind` | {'str': 1903} |
| `playwrightServerPssKb` | {'int': 1903} |
| `playwrightWorkerPssKb` | {'int': 1903} |
| `sandHostPssKb` | {'int': 1903} |
| `sessionSyncPssKb` | {'int': 1903} |
| `supervisorPssKb` | {'int': 1903} |
| `uaGovernorPssKb` | {'int': 1903} |
| `unrecognizedNodeProcesses` | {'int': 1903} |
| `unrecognizedNodePssKb` | {'int': 1903} |
| `webBotAuthPssKb` | {'int': 1903} |
| `windowRouterPssKb` | {'int': 1903} |
| `xfcePanelPssKb` | {'int': 1903} |
| `xvfbPssKb` | {'int': 1903} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 484} |
| `kind` | {'str': 484} |
| `source` | {'str': 484} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1903 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
