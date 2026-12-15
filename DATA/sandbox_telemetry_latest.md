# sandbox_telemetry_parse — 2026-12-15 08:27:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2413377 lines=5298
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2355 |
| `process_role_sample` | 2355 |
| `store_fuse_start` | 580 |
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
| `chromeBrowserPssKb` | {'int': 2355} |
| `chromeGpuPssKb` | {'int': 2355} |
| `chromeOtherPssKb` | {'int': 2355} |
| `chromeProcesses` | {'int': 2355} |
| `chromeProfiles` | {'int': 2355} |
| `chromeRendererMaxPssKb` | {'int': 2355} |
| `chromeRendererPssKb` | {'int': 2355} |
| `chromeRenderers` | {'int': 2355} |
| `chromeTabs` | {'int': 2355} |
| `chromeTabsProbedProfiles` | {'int': 2355} |
| `chromeUtilityPssKb` | {'int': 2355} |
| `desktopPssKb` | {'int': 2355} |
| `hostPssKb` | {'int': 2355} |
| `kind` | {'str': 2355} |
| `memAvailableKb` | {'int': 2355} |
| `memTotalKb` | {'int': 2355} |
| `otherPssKb` | {'int': 2355} |
| `processes` | {'int': 2355} |
| `pssFallbackProcesses` | {'int': 2355} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2355} |
| `boundedLogPssKb` | {'int': 2355} |
| `boxNodeOtherPssKb` | {'int': 2355} |
| `cookiePersistPssKb` | {'int': 2355} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2355} |
| `execDaemonWindowProcesses` | {'int': 2355} |
| `execDaemonWindowPssKb` | {'int': 2355} |
| `kind` | {'str': 2355} |
| `playwrightServerPssKb` | {'int': 2355} |
| `playwrightWorkerPssKb` | {'int': 2355} |
| `sandHostPssKb` | {'int': 2355} |
| `sessionSyncPssKb` | {'int': 2355} |
| `supervisorPssKb` | {'int': 2355} |
| `uaGovernorPssKb` | {'int': 2355} |
| `unrecognizedNodeProcesses` | {'int': 2355} |
| `unrecognizedNodePssKb` | {'int': 2355} |
| `webBotAuthPssKb` | {'int': 2355} |
| `windowRouterPssKb` | {'int': 2355} |
| `xfcePanelPssKb` | {'int': 2355} |
| `xvfbPssKb` | {'int': 2355} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 580} |
| `kind` | {'str': 580} |
| `source` | {'str': 580} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2355 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
