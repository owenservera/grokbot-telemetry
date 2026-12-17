# sandbox_telemetry_parse — 2026-12-17 07:32:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4504816 lines=9796
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4392 |
| `process_role_sample` | 4392 |
| `store_fuse_start` | 1002 |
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
| `chromeBrowserPssKb` | {'int': 4392} |
| `chromeGpuPssKb` | {'int': 4392} |
| `chromeOtherPssKb` | {'int': 4392} |
| `chromeProcesses` | {'int': 4392} |
| `chromeProfiles` | {'int': 4392} |
| `chromeRendererMaxPssKb` | {'int': 4392} |
| `chromeRendererPssKb` | {'int': 4392} |
| `chromeRenderers` | {'int': 4392} |
| `chromeTabs` | {'int': 4392} |
| `chromeTabsProbedProfiles` | {'int': 4392} |
| `chromeUtilityPssKb` | {'int': 4392} |
| `desktopPssKb` | {'int': 4392} |
| `hostPssKb` | {'int': 4392} |
| `kind` | {'str': 4392} |
| `memAvailableKb` | {'int': 4392} |
| `memTotalKb` | {'int': 4392} |
| `otherPssKb` | {'int': 4392} |
| `processes` | {'int': 4392} |
| `pssFallbackProcesses` | {'int': 4392} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4392} |
| `boundedLogPssKb` | {'int': 4392} |
| `boxNodeOtherPssKb` | {'int': 4392} |
| `cookiePersistPssKb` | {'int': 4392} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4392} |
| `execDaemonWindowProcesses` | {'int': 4392} |
| `execDaemonWindowPssKb` | {'int': 4392} |
| `kind` | {'str': 4392} |
| `playwrightServerPssKb` | {'int': 4392} |
| `playwrightWorkerPssKb` | {'int': 4392} |
| `sandHostPssKb` | {'int': 4392} |
| `sessionSyncPssKb` | {'int': 4392} |
| `supervisorPssKb` | {'int': 4392} |
| `uaGovernorPssKb` | {'int': 4392} |
| `unrecognizedNodeProcesses` | {'int': 4392} |
| `unrecognizedNodePssKb` | {'int': 4392} |
| `webBotAuthPssKb` | {'int': 4392} |
| `windowRouterPssKb` | {'int': 4392} |
| `xfcePanelPssKb` | {'int': 4392} |
| `xvfbPssKb` | {'int': 4392} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1002} |
| `kind` | {'str': 1002} |
| `source` | {'str': 1002} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4392 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
