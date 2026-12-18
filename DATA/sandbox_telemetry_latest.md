# sandbox_telemetry_parse — 2026-12-18 18:38:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6043495 lines=13116
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5894 |
| `process_role_sample` | 5894 |
| `store_fuse_start` | 1318 |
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
| `chromeBrowserPssKb` | {'int': 5894} |
| `chromeGpuPssKb` | {'int': 5894} |
| `chromeOtherPssKb` | {'int': 5894} |
| `chromeProcesses` | {'int': 5894} |
| `chromeProfiles` | {'int': 5894} |
| `chromeRendererMaxPssKb` | {'int': 5894} |
| `chromeRendererPssKb` | {'int': 5894} |
| `chromeRenderers` | {'int': 5894} |
| `chromeTabs` | {'int': 5894} |
| `chromeTabsProbedProfiles` | {'int': 5894} |
| `chromeUtilityPssKb` | {'int': 5894} |
| `desktopPssKb` | {'int': 5894} |
| `hostPssKb` | {'int': 5894} |
| `kind` | {'str': 5894} |
| `memAvailableKb` | {'int': 5894} |
| `memTotalKb` | {'int': 5894} |
| `otherPssKb` | {'int': 5894} |
| `processes` | {'int': 5894} |
| `pssFallbackProcesses` | {'int': 5894} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5894} |
| `boundedLogPssKb` | {'int': 5894} |
| `boxNodeOtherPssKb` | {'int': 5894} |
| `cookiePersistPssKb` | {'int': 5894} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5894} |
| `execDaemonWindowProcesses` | {'int': 5894} |
| `execDaemonWindowPssKb` | {'int': 5894} |
| `kind` | {'str': 5894} |
| `playwrightServerPssKb` | {'int': 5894} |
| `playwrightWorkerPssKb` | {'int': 5894} |
| `sandHostPssKb` | {'int': 5894} |
| `sessionSyncPssKb` | {'int': 5894} |
| `supervisorPssKb` | {'int': 5894} |
| `uaGovernorPssKb` | {'int': 5894} |
| `unrecognizedNodeProcesses` | {'int': 5894} |
| `unrecognizedNodePssKb` | {'int': 5894} |
| `webBotAuthPssKb` | {'int': 5894} |
| `windowRouterPssKb` | {'int': 5894} |
| `xfcePanelPssKb` | {'int': 5894} |
| `xvfbPssKb` | {'int': 5894} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1318} |
| `kind` | {'str': 1318} |
| `source` | {'str': 1318} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5894 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
