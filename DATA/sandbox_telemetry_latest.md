# sandbox_telemetry_parse — 2026-12-15 03:06:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2184093 lines=4799
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2132 |
| `process_role_sample` | 2132 |
| `store_fuse_start` | 527 |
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
| `chromeBrowserPssKb` | {'int': 2132} |
| `chromeGpuPssKb` | {'int': 2132} |
| `chromeOtherPssKb` | {'int': 2132} |
| `chromeProcesses` | {'int': 2132} |
| `chromeProfiles` | {'int': 2132} |
| `chromeRendererMaxPssKb` | {'int': 2132} |
| `chromeRendererPssKb` | {'int': 2132} |
| `chromeRenderers` | {'int': 2132} |
| `chromeTabs` | {'int': 2132} |
| `chromeTabsProbedProfiles` | {'int': 2132} |
| `chromeUtilityPssKb` | {'int': 2132} |
| `desktopPssKb` | {'int': 2132} |
| `hostPssKb` | {'int': 2132} |
| `kind` | {'str': 2132} |
| `memAvailableKb` | {'int': 2132} |
| `memTotalKb` | {'int': 2132} |
| `otherPssKb` | {'int': 2132} |
| `processes` | {'int': 2132} |
| `pssFallbackProcesses` | {'int': 2132} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2132} |
| `boundedLogPssKb` | {'int': 2132} |
| `boxNodeOtherPssKb` | {'int': 2132} |
| `cookiePersistPssKb` | {'int': 2132} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2132} |
| `execDaemonWindowProcesses` | {'int': 2132} |
| `execDaemonWindowPssKb` | {'int': 2132} |
| `kind` | {'str': 2132} |
| `playwrightServerPssKb` | {'int': 2132} |
| `playwrightWorkerPssKb` | {'int': 2132} |
| `sandHostPssKb` | {'int': 2132} |
| `sessionSyncPssKb` | {'int': 2132} |
| `supervisorPssKb` | {'int': 2132} |
| `uaGovernorPssKb` | {'int': 2132} |
| `unrecognizedNodeProcesses` | {'int': 2132} |
| `unrecognizedNodePssKb` | {'int': 2132} |
| `webBotAuthPssKb` | {'int': 2132} |
| `windowRouterPssKb` | {'int': 2132} |
| `xfcePanelPssKb` | {'int': 2132} |
| `xvfbPssKb` | {'int': 2132} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 527} |
| `kind` | {'str': 527} |
| `source` | {'str': 527} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2132 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
