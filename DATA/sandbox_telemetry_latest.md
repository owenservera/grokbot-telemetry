# sandbox_telemetry_parse — 2026-12-16 15:02:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3739932 lines=8164
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3646 |
| `process_role_sample` | 3646 |
| `store_fuse_start` | 862 |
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
| `chromeBrowserPssKb` | {'int': 3646} |
| `chromeGpuPssKb` | {'int': 3646} |
| `chromeOtherPssKb` | {'int': 3646} |
| `chromeProcesses` | {'int': 3646} |
| `chromeProfiles` | {'int': 3646} |
| `chromeRendererMaxPssKb` | {'int': 3646} |
| `chromeRendererPssKb` | {'int': 3646} |
| `chromeRenderers` | {'int': 3646} |
| `chromeTabs` | {'int': 3646} |
| `chromeTabsProbedProfiles` | {'int': 3646} |
| `chromeUtilityPssKb` | {'int': 3646} |
| `desktopPssKb` | {'int': 3646} |
| `hostPssKb` | {'int': 3646} |
| `kind` | {'str': 3646} |
| `memAvailableKb` | {'int': 3646} |
| `memTotalKb` | {'int': 3646} |
| `otherPssKb` | {'int': 3646} |
| `processes` | {'int': 3646} |
| `pssFallbackProcesses` | {'int': 3646} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3646} |
| `boundedLogPssKb` | {'int': 3646} |
| `boxNodeOtherPssKb` | {'int': 3646} |
| `cookiePersistPssKb` | {'int': 3646} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3646} |
| `execDaemonWindowProcesses` | {'int': 3646} |
| `execDaemonWindowPssKb` | {'int': 3646} |
| `kind` | {'str': 3646} |
| `playwrightServerPssKb` | {'int': 3646} |
| `playwrightWorkerPssKb` | {'int': 3646} |
| `sandHostPssKb` | {'int': 3646} |
| `sessionSyncPssKb` | {'int': 3646} |
| `supervisorPssKb` | {'int': 3646} |
| `uaGovernorPssKb` | {'int': 3646} |
| `unrecognizedNodeProcesses` | {'int': 3646} |
| `unrecognizedNodePssKb` | {'int': 3646} |
| `webBotAuthPssKb` | {'int': 3646} |
| `windowRouterPssKb` | {'int': 3646} |
| `xfcePanelPssKb` | {'int': 3646} |
| `xvfbPssKb` | {'int': 3646} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 862} |
| `kind` | {'str': 862} |
| `source` | {'str': 862} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3646 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
