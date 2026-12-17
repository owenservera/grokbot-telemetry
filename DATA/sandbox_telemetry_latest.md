# sandbox_telemetry_parse — 2026-12-17 19:53:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5072219 lines=11013
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4945 |
| `process_role_sample` | 4945 |
| `store_fuse_start` | 1113 |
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
| `chromeBrowserPssKb` | {'int': 4945} |
| `chromeGpuPssKb` | {'int': 4945} |
| `chromeOtherPssKb` | {'int': 4945} |
| `chromeProcesses` | {'int': 4945} |
| `chromeProfiles` | {'int': 4945} |
| `chromeRendererMaxPssKb` | {'int': 4945} |
| `chromeRendererPssKb` | {'int': 4945} |
| `chromeRenderers` | {'int': 4945} |
| `chromeTabs` | {'int': 4945} |
| `chromeTabsProbedProfiles` | {'int': 4945} |
| `chromeUtilityPssKb` | {'int': 4945} |
| `desktopPssKb` | {'int': 4945} |
| `hostPssKb` | {'int': 4945} |
| `kind` | {'str': 4945} |
| `memAvailableKb` | {'int': 4945} |
| `memTotalKb` | {'int': 4945} |
| `otherPssKb` | {'int': 4945} |
| `processes` | {'int': 4945} |
| `pssFallbackProcesses` | {'int': 4945} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4945} |
| `boundedLogPssKb` | {'int': 4945} |
| `boxNodeOtherPssKb` | {'int': 4945} |
| `cookiePersistPssKb` | {'int': 4945} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4945} |
| `execDaemonWindowProcesses` | {'int': 4945} |
| `execDaemonWindowPssKb` | {'int': 4945} |
| `kind` | {'str': 4945} |
| `playwrightServerPssKb` | {'int': 4945} |
| `playwrightWorkerPssKb` | {'int': 4945} |
| `sandHostPssKb` | {'int': 4945} |
| `sessionSyncPssKb` | {'int': 4945} |
| `supervisorPssKb` | {'int': 4945} |
| `uaGovernorPssKb` | {'int': 4945} |
| `unrecognizedNodeProcesses` | {'int': 4945} |
| `unrecognizedNodePssKb` | {'int': 4945} |
| `webBotAuthPssKb` | {'int': 4945} |
| `windowRouterPssKb` | {'int': 4945} |
| `xfcePanelPssKb` | {'int': 4945} |
| `xvfbPssKb` | {'int': 4945} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1113} |
| `kind` | {'str': 1113} |
| `source` | {'str': 1113} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4945 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
