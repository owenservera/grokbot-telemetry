# sandbox_telemetry_parse — 2026-12-15 13:58:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2651018 lines=5817
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2586 |
| `process_role_sample` | 2586 |
| `store_fuse_start` | 637 |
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
| `chromeBrowserPssKb` | {'int': 2586} |
| `chromeGpuPssKb` | {'int': 2586} |
| `chromeOtherPssKb` | {'int': 2586} |
| `chromeProcesses` | {'int': 2586} |
| `chromeProfiles` | {'int': 2586} |
| `chromeRendererMaxPssKb` | {'int': 2586} |
| `chromeRendererPssKb` | {'int': 2586} |
| `chromeRenderers` | {'int': 2586} |
| `chromeTabs` | {'int': 2586} |
| `chromeTabsProbedProfiles` | {'int': 2586} |
| `chromeUtilityPssKb` | {'int': 2586} |
| `desktopPssKb` | {'int': 2586} |
| `hostPssKb` | {'int': 2586} |
| `kind` | {'str': 2586} |
| `memAvailableKb` | {'int': 2586} |
| `memTotalKb` | {'int': 2586} |
| `otherPssKb` | {'int': 2586} |
| `processes` | {'int': 2586} |
| `pssFallbackProcesses` | {'int': 2586} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2586} |
| `boundedLogPssKb` | {'int': 2586} |
| `boxNodeOtherPssKb` | {'int': 2586} |
| `cookiePersistPssKb` | {'int': 2586} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2586} |
| `execDaemonWindowProcesses` | {'int': 2586} |
| `execDaemonWindowPssKb` | {'int': 2586} |
| `kind` | {'str': 2586} |
| `playwrightServerPssKb` | {'int': 2586} |
| `playwrightWorkerPssKb` | {'int': 2586} |
| `sandHostPssKb` | {'int': 2586} |
| `sessionSyncPssKb` | {'int': 2586} |
| `supervisorPssKb` | {'int': 2586} |
| `uaGovernorPssKb` | {'int': 2586} |
| `unrecognizedNodeProcesses` | {'int': 2586} |
| `unrecognizedNodePssKb` | {'int': 2586} |
| `webBotAuthPssKb` | {'int': 2586} |
| `windowRouterPssKb` | {'int': 2586} |
| `xfcePanelPssKb` | {'int': 2586} |
| `xvfbPssKb` | {'int': 2586} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 637} |
| `kind` | {'str': 637} |
| `source` | {'str': 637} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2586 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
