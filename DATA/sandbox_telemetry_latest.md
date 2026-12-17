# sandbox_telemetry_parse — 2026-12-17 01:36:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4237641 lines=9219
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4132 |
| `process_role_sample` | 4132 |
| `store_fuse_start` | 945 |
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
| `chromeBrowserPssKb` | {'int': 4132} |
| `chromeGpuPssKb` | {'int': 4132} |
| `chromeOtherPssKb` | {'int': 4132} |
| `chromeProcesses` | {'int': 4132} |
| `chromeProfiles` | {'int': 4132} |
| `chromeRendererMaxPssKb` | {'int': 4132} |
| `chromeRendererPssKb` | {'int': 4132} |
| `chromeRenderers` | {'int': 4132} |
| `chromeTabs` | {'int': 4132} |
| `chromeTabsProbedProfiles` | {'int': 4132} |
| `chromeUtilityPssKb` | {'int': 4132} |
| `desktopPssKb` | {'int': 4132} |
| `hostPssKb` | {'int': 4132} |
| `kind` | {'str': 4132} |
| `memAvailableKb` | {'int': 4132} |
| `memTotalKb` | {'int': 4132} |
| `otherPssKb` | {'int': 4132} |
| `processes` | {'int': 4132} |
| `pssFallbackProcesses` | {'int': 4132} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4132} |
| `boundedLogPssKb` | {'int': 4132} |
| `boxNodeOtherPssKb` | {'int': 4132} |
| `cookiePersistPssKb` | {'int': 4132} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4132} |
| `execDaemonWindowProcesses` | {'int': 4132} |
| `execDaemonWindowPssKb` | {'int': 4132} |
| `kind` | {'str': 4132} |
| `playwrightServerPssKb` | {'int': 4132} |
| `playwrightWorkerPssKb` | {'int': 4132} |
| `sandHostPssKb` | {'int': 4132} |
| `sessionSyncPssKb` | {'int': 4132} |
| `supervisorPssKb` | {'int': 4132} |
| `uaGovernorPssKb` | {'int': 4132} |
| `unrecognizedNodeProcesses` | {'int': 4132} |
| `unrecognizedNodePssKb` | {'int': 4132} |
| `webBotAuthPssKb` | {'int': 4132} |
| `windowRouterPssKb` | {'int': 4132} |
| `xfcePanelPssKb` | {'int': 4132} |
| `xvfbPssKb` | {'int': 4132} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 945} |
| `kind` | {'str': 945} |
| `source` | {'str': 945} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4132 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
