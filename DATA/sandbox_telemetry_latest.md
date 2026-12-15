# sandbox_telemetry_parse — 2026-12-15 10:59:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2517504 lines=5528
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2456 |
| `process_role_sample` | 2456 |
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
| `chromeBrowserPssKb` | {'int': 2456} |
| `chromeGpuPssKb` | {'int': 2456} |
| `chromeOtherPssKb` | {'int': 2456} |
| `chromeProcesses` | {'int': 2456} |
| `chromeProfiles` | {'int': 2456} |
| `chromeRendererMaxPssKb` | {'int': 2456} |
| `chromeRendererPssKb` | {'int': 2456} |
| `chromeRenderers` | {'int': 2456} |
| `chromeTabs` | {'int': 2456} |
| `chromeTabsProbedProfiles` | {'int': 2456} |
| `chromeUtilityPssKb` | {'int': 2456} |
| `desktopPssKb` | {'int': 2456} |
| `hostPssKb` | {'int': 2456} |
| `kind` | {'str': 2456} |
| `memAvailableKb` | {'int': 2456} |
| `memTotalKb` | {'int': 2456} |
| `otherPssKb` | {'int': 2456} |
| `processes` | {'int': 2456} |
| `pssFallbackProcesses` | {'int': 2456} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2456} |
| `boundedLogPssKb` | {'int': 2456} |
| `boxNodeOtherPssKb` | {'int': 2456} |
| `cookiePersistPssKb` | {'int': 2456} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2456} |
| `execDaemonWindowProcesses` | {'int': 2456} |
| `execDaemonWindowPssKb` | {'int': 2456} |
| `kind` | {'str': 2456} |
| `playwrightServerPssKb` | {'int': 2456} |
| `playwrightWorkerPssKb` | {'int': 2456} |
| `sandHostPssKb` | {'int': 2456} |
| `sessionSyncPssKb` | {'int': 2456} |
| `supervisorPssKb` | {'int': 2456} |
| `uaGovernorPssKb` | {'int': 2456} |
| `unrecognizedNodeProcesses` | {'int': 2456} |
| `unrecognizedNodePssKb` | {'int': 2456} |
| `webBotAuthPssKb` | {'int': 2456} |
| `windowRouterPssKb` | {'int': 2456} |
| `xfcePanelPssKb` | {'int': 2456} |
| `xvfbPssKb` | {'int': 2456} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 608} |
| `kind` | {'str': 608} |
| `source` | {'str': 608} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2456 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
