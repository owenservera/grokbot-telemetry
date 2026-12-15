# sandbox_telemetry_parse — 2026-12-15 22:16:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3019595 lines=6610
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2945 |
| `process_role_sample` | 2945 |
| `store_fuse_start` | 710 |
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
| `chromeBrowserPssKb` | {'int': 2945} |
| `chromeGpuPssKb` | {'int': 2945} |
| `chromeOtherPssKb` | {'int': 2945} |
| `chromeProcesses` | {'int': 2945} |
| `chromeProfiles` | {'int': 2945} |
| `chromeRendererMaxPssKb` | {'int': 2945} |
| `chromeRendererPssKb` | {'int': 2945} |
| `chromeRenderers` | {'int': 2945} |
| `chromeTabs` | {'int': 2945} |
| `chromeTabsProbedProfiles` | {'int': 2945} |
| `chromeUtilityPssKb` | {'int': 2945} |
| `desktopPssKb` | {'int': 2945} |
| `hostPssKb` | {'int': 2945} |
| `kind` | {'str': 2945} |
| `memAvailableKb` | {'int': 2945} |
| `memTotalKb` | {'int': 2945} |
| `otherPssKb` | {'int': 2945} |
| `processes` | {'int': 2945} |
| `pssFallbackProcesses` | {'int': 2945} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2945} |
| `boundedLogPssKb` | {'int': 2945} |
| `boxNodeOtherPssKb` | {'int': 2945} |
| `cookiePersistPssKb` | {'int': 2945} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2945} |
| `execDaemonWindowProcesses` | {'int': 2945} |
| `execDaemonWindowPssKb` | {'int': 2945} |
| `kind` | {'str': 2945} |
| `playwrightServerPssKb` | {'int': 2945} |
| `playwrightWorkerPssKb` | {'int': 2945} |
| `sandHostPssKb` | {'int': 2945} |
| `sessionSyncPssKb` | {'int': 2945} |
| `supervisorPssKb` | {'int': 2945} |
| `uaGovernorPssKb` | {'int': 2945} |
| `unrecognizedNodeProcesses` | {'int': 2945} |
| `unrecognizedNodePssKb` | {'int': 2945} |
| `webBotAuthPssKb` | {'int': 2945} |
| `windowRouterPssKb` | {'int': 2945} |
| `xfcePanelPssKb` | {'int': 2945} |
| `xvfbPssKb` | {'int': 2945} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 710} |
| `kind` | {'str': 710} |
| `source` | {'str': 710} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2945 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
