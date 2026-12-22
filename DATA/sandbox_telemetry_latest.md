# sandbox_telemetry_parse — 2026-12-22 20:15:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7872331 lines=17077
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7680 |
| `process_role_sample` | 7680 |
| `store_fuse_start` | 1705 |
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
| `chromeBrowserPssKb` | {'int': 7680} |
| `chromeGpuPssKb` | {'int': 7680} |
| `chromeOtherPssKb` | {'int': 7680} |
| `chromeProcesses` | {'int': 7680} |
| `chromeProfiles` | {'int': 7680} |
| `chromeRendererMaxPssKb` | {'int': 7680} |
| `chromeRendererPssKb` | {'int': 7680} |
| `chromeRenderers` | {'int': 7680} |
| `chromeTabs` | {'int': 7680} |
| `chromeTabsProbedProfiles` | {'int': 7680} |
| `chromeUtilityPssKb` | {'int': 7680} |
| `desktopPssKb` | {'int': 7680} |
| `hostPssKb` | {'int': 7680} |
| `kind` | {'str': 7680} |
| `memAvailableKb` | {'int': 7680} |
| `memTotalKb` | {'int': 7680} |
| `otherPssKb` | {'int': 7680} |
| `processes` | {'int': 7680} |
| `pssFallbackProcesses` | {'int': 7680} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7680} |
| `boundedLogPssKb` | {'int': 7680} |
| `boxNodeOtherPssKb` | {'int': 7680} |
| `cookiePersistPssKb` | {'int': 7680} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7680} |
| `execDaemonWindowProcesses` | {'int': 7680} |
| `execDaemonWindowPssKb` | {'int': 7680} |
| `kind` | {'str': 7680} |
| `playwrightServerPssKb` | {'int': 7680} |
| `playwrightWorkerPssKb` | {'int': 7680} |
| `sandHostPssKb` | {'int': 7680} |
| `sessionSyncPssKb` | {'int': 7680} |
| `supervisorPssKb` | {'int': 7680} |
| `uaGovernorPssKb` | {'int': 7680} |
| `unrecognizedNodeProcesses` | {'int': 7680} |
| `unrecognizedNodePssKb` | {'int': 7680} |
| `webBotAuthPssKb` | {'int': 7680} |
| `windowRouterPssKb` | {'int': 7680} |
| `xfcePanelPssKb` | {'int': 7680} |
| `xvfbPssKb` | {'int': 7680} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1705} |
| `kind` | {'str': 1705} |
| `source` | {'str': 1705} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7680 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
