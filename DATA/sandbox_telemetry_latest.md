# sandbox_telemetry_parse — 2026-12-23 05:31:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8250758 lines=17897
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8048 |
| `process_role_sample` | 8048 |
| `store_fuse_start` | 1789 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 8048} |
| `chromeGpuPssKb` | {'int': 8048} |
| `chromeOtherPssKb` | {'int': 8048} |
| `chromeProcesses` | {'int': 8048} |
| `chromeProfiles` | {'int': 8048} |
| `chromeRendererMaxPssKb` | {'int': 8048} |
| `chromeRendererPssKb` | {'int': 8048} |
| `chromeRenderers` | {'int': 8048} |
| `chromeTabs` | {'int': 8048} |
| `chromeTabsProbedProfiles` | {'int': 8048} |
| `chromeUtilityPssKb` | {'int': 8048} |
| `desktopPssKb` | {'int': 8048} |
| `hostPssKb` | {'int': 8048} |
| `kind` | {'str': 8048} |
| `memAvailableKb` | {'int': 8048} |
| `memTotalKb` | {'int': 8048} |
| `otherPssKb` | {'int': 8048} |
| `processes` | {'int': 8048} |
| `pssFallbackProcesses` | {'int': 8048} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 8048} |
| `boundedLogPssKb` | {'int': 8048} |
| `boxNodeOtherPssKb` | {'int': 8048} |
| `cookiePersistPssKb` | {'int': 8048} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 8048} |
| `execDaemonWindowProcesses` | {'int': 8048} |
| `execDaemonWindowPssKb` | {'int': 8048} |
| `kind` | {'str': 8048} |
| `playwrightServerPssKb` | {'int': 8048} |
| `playwrightWorkerPssKb` | {'int': 8048} |
| `sandHostPssKb` | {'int': 8048} |
| `sessionSyncPssKb` | {'int': 8048} |
| `supervisorPssKb` | {'int': 8048} |
| `uaGovernorPssKb` | {'int': 8048} |
| `unrecognizedNodeProcesses` | {'int': 8048} |
| `unrecognizedNodePssKb` | {'int': 8048} |
| `webBotAuthPssKb` | {'int': 8048} |
| `windowRouterPssKb` | {'int': 8048} |
| `xfcePanelPssKb` | {'int': 8048} |
| `xvfbPssKb` | {'int': 8048} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1789} |
| `kind` | {'str': 1789} |
| `source` | {'str': 1789} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=8048 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
