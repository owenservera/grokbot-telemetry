# sandbox_telemetry_parse — 2026-12-16 08:34:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3458929 lines=7564
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3372 |
| `process_role_sample` | 3372 |
| `store_fuse_start` | 810 |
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
| `chromeBrowserPssKb` | {'int': 3372} |
| `chromeGpuPssKb` | {'int': 3372} |
| `chromeOtherPssKb` | {'int': 3372} |
| `chromeProcesses` | {'int': 3372} |
| `chromeProfiles` | {'int': 3372} |
| `chromeRendererMaxPssKb` | {'int': 3372} |
| `chromeRendererPssKb` | {'int': 3372} |
| `chromeRenderers` | {'int': 3372} |
| `chromeTabs` | {'int': 3372} |
| `chromeTabsProbedProfiles` | {'int': 3372} |
| `chromeUtilityPssKb` | {'int': 3372} |
| `desktopPssKb` | {'int': 3372} |
| `hostPssKb` | {'int': 3372} |
| `kind` | {'str': 3372} |
| `memAvailableKb` | {'int': 3372} |
| `memTotalKb` | {'int': 3372} |
| `otherPssKb` | {'int': 3372} |
| `processes` | {'int': 3372} |
| `pssFallbackProcesses` | {'int': 3372} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3372} |
| `boundedLogPssKb` | {'int': 3372} |
| `boxNodeOtherPssKb` | {'int': 3372} |
| `cookiePersistPssKb` | {'int': 3372} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3372} |
| `execDaemonWindowProcesses` | {'int': 3372} |
| `execDaemonWindowPssKb` | {'int': 3372} |
| `kind` | {'str': 3372} |
| `playwrightServerPssKb` | {'int': 3372} |
| `playwrightWorkerPssKb` | {'int': 3372} |
| `sandHostPssKb` | {'int': 3372} |
| `sessionSyncPssKb` | {'int': 3372} |
| `supervisorPssKb` | {'int': 3372} |
| `uaGovernorPssKb` | {'int': 3372} |
| `unrecognizedNodeProcesses` | {'int': 3372} |
| `unrecognizedNodePssKb` | {'int': 3372} |
| `webBotAuthPssKb` | {'int': 3372} |
| `windowRouterPssKb` | {'int': 3372} |
| `xfcePanelPssKb` | {'int': 3372} |
| `xvfbPssKb` | {'int': 3372} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 810} |
| `kind` | {'str': 810} |
| `source` | {'str': 810} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3372 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
