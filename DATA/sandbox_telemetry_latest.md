# sandbox_telemetry_parse — 2026-12-15 07:29:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2375173 lines=5213
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2318 |
| `process_role_sample` | 2318 |
| `store_fuse_start` | 569 |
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
| `chromeBrowserPssKb` | {'int': 2318} |
| `chromeGpuPssKb` | {'int': 2318} |
| `chromeOtherPssKb` | {'int': 2318} |
| `chromeProcesses` | {'int': 2318} |
| `chromeProfiles` | {'int': 2318} |
| `chromeRendererMaxPssKb` | {'int': 2318} |
| `chromeRendererPssKb` | {'int': 2318} |
| `chromeRenderers` | {'int': 2318} |
| `chromeTabs` | {'int': 2318} |
| `chromeTabsProbedProfiles` | {'int': 2318} |
| `chromeUtilityPssKb` | {'int': 2318} |
| `desktopPssKb` | {'int': 2318} |
| `hostPssKb` | {'int': 2318} |
| `kind` | {'str': 2318} |
| `memAvailableKb` | {'int': 2318} |
| `memTotalKb` | {'int': 2318} |
| `otherPssKb` | {'int': 2318} |
| `processes` | {'int': 2318} |
| `pssFallbackProcesses` | {'int': 2318} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2318} |
| `boundedLogPssKb` | {'int': 2318} |
| `boxNodeOtherPssKb` | {'int': 2318} |
| `cookiePersistPssKb` | {'int': 2318} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2318} |
| `execDaemonWindowProcesses` | {'int': 2318} |
| `execDaemonWindowPssKb` | {'int': 2318} |
| `kind` | {'str': 2318} |
| `playwrightServerPssKb` | {'int': 2318} |
| `playwrightWorkerPssKb` | {'int': 2318} |
| `sandHostPssKb` | {'int': 2318} |
| `sessionSyncPssKb` | {'int': 2318} |
| `supervisorPssKb` | {'int': 2318} |
| `uaGovernorPssKb` | {'int': 2318} |
| `unrecognizedNodeProcesses` | {'int': 2318} |
| `unrecognizedNodePssKb` | {'int': 2318} |
| `webBotAuthPssKb` | {'int': 2318} |
| `windowRouterPssKb` | {'int': 2318} |
| `xfcePanelPssKb` | {'int': 2318} |
| `xvfbPssKb` | {'int': 2318} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 569} |
| `kind` | {'str': 569} |
| `source` | {'str': 569} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2318 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
