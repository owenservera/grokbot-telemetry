# sandbox_telemetry_parse — 2026-12-18 03:16:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5391026 lines=11699
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5256 |
| `process_role_sample` | 5256 |
| `store_fuse_start` | 1177 |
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
| `chromeBrowserPssKb` | {'int': 5256} |
| `chromeGpuPssKb` | {'int': 5256} |
| `chromeOtherPssKb` | {'int': 5256} |
| `chromeProcesses` | {'int': 5256} |
| `chromeProfiles` | {'int': 5256} |
| `chromeRendererMaxPssKb` | {'int': 5256} |
| `chromeRendererPssKb` | {'int': 5256} |
| `chromeRenderers` | {'int': 5256} |
| `chromeTabs` | {'int': 5256} |
| `chromeTabsProbedProfiles` | {'int': 5256} |
| `chromeUtilityPssKb` | {'int': 5256} |
| `desktopPssKb` | {'int': 5256} |
| `hostPssKb` | {'int': 5256} |
| `kind` | {'str': 5256} |
| `memAvailableKb` | {'int': 5256} |
| `memTotalKb` | {'int': 5256} |
| `otherPssKb` | {'int': 5256} |
| `processes` | {'int': 5256} |
| `pssFallbackProcesses` | {'int': 5256} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5256} |
| `boundedLogPssKb` | {'int': 5256} |
| `boxNodeOtherPssKb` | {'int': 5256} |
| `cookiePersistPssKb` | {'int': 5256} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5256} |
| `execDaemonWindowProcesses` | {'int': 5256} |
| `execDaemonWindowPssKb` | {'int': 5256} |
| `kind` | {'str': 5256} |
| `playwrightServerPssKb` | {'int': 5256} |
| `playwrightWorkerPssKb` | {'int': 5256} |
| `sandHostPssKb` | {'int': 5256} |
| `sessionSyncPssKb` | {'int': 5256} |
| `supervisorPssKb` | {'int': 5256} |
| `uaGovernorPssKb` | {'int': 5256} |
| `unrecognizedNodeProcesses` | {'int': 5256} |
| `unrecognizedNodePssKb` | {'int': 5256} |
| `webBotAuthPssKb` | {'int': 5256} |
| `windowRouterPssKb` | {'int': 5256} |
| `xfcePanelPssKb` | {'int': 5256} |
| `xvfbPssKb` | {'int': 5256} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1177} |
| `kind` | {'str': 1177} |
| `source` | {'str': 1177} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5256 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
