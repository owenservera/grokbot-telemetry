# sandbox_telemetry_parse — 2026-12-15 16:37:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2762232 lines=6061
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2694 |
| `process_role_sample` | 2694 |
| `store_fuse_start` | 663 |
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
| `chromeBrowserPssKb` | {'int': 2694} |
| `chromeGpuPssKb` | {'int': 2694} |
| `chromeOtherPssKb` | {'int': 2694} |
| `chromeProcesses` | {'int': 2694} |
| `chromeProfiles` | {'int': 2694} |
| `chromeRendererMaxPssKb` | {'int': 2694} |
| `chromeRendererPssKb` | {'int': 2694} |
| `chromeRenderers` | {'int': 2694} |
| `chromeTabs` | {'int': 2694} |
| `chromeTabsProbedProfiles` | {'int': 2694} |
| `chromeUtilityPssKb` | {'int': 2694} |
| `desktopPssKb` | {'int': 2694} |
| `hostPssKb` | {'int': 2694} |
| `kind` | {'str': 2694} |
| `memAvailableKb` | {'int': 2694} |
| `memTotalKb` | {'int': 2694} |
| `otherPssKb` | {'int': 2694} |
| `processes` | {'int': 2694} |
| `pssFallbackProcesses` | {'int': 2694} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2694} |
| `boundedLogPssKb` | {'int': 2694} |
| `boxNodeOtherPssKb` | {'int': 2694} |
| `cookiePersistPssKb` | {'int': 2694} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2694} |
| `execDaemonWindowProcesses` | {'int': 2694} |
| `execDaemonWindowPssKb` | {'int': 2694} |
| `kind` | {'str': 2694} |
| `playwrightServerPssKb` | {'int': 2694} |
| `playwrightWorkerPssKb` | {'int': 2694} |
| `sandHostPssKb` | {'int': 2694} |
| `sessionSyncPssKb` | {'int': 2694} |
| `supervisorPssKb` | {'int': 2694} |
| `uaGovernorPssKb` | {'int': 2694} |
| `unrecognizedNodeProcesses` | {'int': 2694} |
| `unrecognizedNodePssKb` | {'int': 2694} |
| `webBotAuthPssKb` | {'int': 2694} |
| `windowRouterPssKb` | {'int': 2694} |
| `xfcePanelPssKb` | {'int': 2694} |
| `xvfbPssKb` | {'int': 2694} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 663} |
| `kind` | {'str': 663} |
| `source` | {'str': 663} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2694 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
