# sandbox_telemetry_parse — 2026-12-21 16:36:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6720071 lines=14578
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6556 |
| `process_role_sample` | 6556 |
| `store_fuse_start` | 1454 |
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
| `chromeBrowserPssKb` | {'int': 6556} |
| `chromeGpuPssKb` | {'int': 6556} |
| `chromeOtherPssKb` | {'int': 6556} |
| `chromeProcesses` | {'int': 6556} |
| `chromeProfiles` | {'int': 6556} |
| `chromeRendererMaxPssKb` | {'int': 6556} |
| `chromeRendererPssKb` | {'int': 6556} |
| `chromeRenderers` | {'int': 6556} |
| `chromeTabs` | {'int': 6556} |
| `chromeTabsProbedProfiles` | {'int': 6556} |
| `chromeUtilityPssKb` | {'int': 6556} |
| `desktopPssKb` | {'int': 6556} |
| `hostPssKb` | {'int': 6556} |
| `kind` | {'str': 6556} |
| `memAvailableKb` | {'int': 6556} |
| `memTotalKb` | {'int': 6556} |
| `otherPssKb` | {'int': 6556} |
| `processes` | {'int': 6556} |
| `pssFallbackProcesses` | {'int': 6556} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6556} |
| `boundedLogPssKb` | {'int': 6556} |
| `boxNodeOtherPssKb` | {'int': 6556} |
| `cookiePersistPssKb` | {'int': 6556} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6556} |
| `execDaemonWindowProcesses` | {'int': 6556} |
| `execDaemonWindowPssKb` | {'int': 6556} |
| `kind` | {'str': 6556} |
| `playwrightServerPssKb` | {'int': 6556} |
| `playwrightWorkerPssKb` | {'int': 6556} |
| `sandHostPssKb` | {'int': 6556} |
| `sessionSyncPssKb` | {'int': 6556} |
| `supervisorPssKb` | {'int': 6556} |
| `uaGovernorPssKb` | {'int': 6556} |
| `unrecognizedNodeProcesses` | {'int': 6556} |
| `unrecognizedNodePssKb` | {'int': 6556} |
| `webBotAuthPssKb` | {'int': 6556} |
| `windowRouterPssKb` | {'int': 6556} |
| `xfcePanelPssKb` | {'int': 6556} |
| `xvfbPssKb` | {'int': 6556} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1454} |
| `kind` | {'str': 1454} |
| `source` | {'str': 1454} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6556 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
