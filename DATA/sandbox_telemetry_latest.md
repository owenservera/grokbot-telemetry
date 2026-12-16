# sandbox_telemetry_parse — 2026-12-17 00:22:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4173239 lines=9084
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4069 |
| `process_role_sample` | 4069 |
| `store_fuse_start` | 936 |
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
| `chromeBrowserPssKb` | {'int': 4069} |
| `chromeGpuPssKb` | {'int': 4069} |
| `chromeOtherPssKb` | {'int': 4069} |
| `chromeProcesses` | {'int': 4069} |
| `chromeProfiles` | {'int': 4069} |
| `chromeRendererMaxPssKb` | {'int': 4069} |
| `chromeRendererPssKb` | {'int': 4069} |
| `chromeRenderers` | {'int': 4069} |
| `chromeTabs` | {'int': 4069} |
| `chromeTabsProbedProfiles` | {'int': 4069} |
| `chromeUtilityPssKb` | {'int': 4069} |
| `desktopPssKb` | {'int': 4069} |
| `hostPssKb` | {'int': 4069} |
| `kind` | {'str': 4069} |
| `memAvailableKb` | {'int': 4069} |
| `memTotalKb` | {'int': 4069} |
| `otherPssKb` | {'int': 4069} |
| `processes` | {'int': 4069} |
| `pssFallbackProcesses` | {'int': 4069} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4069} |
| `boundedLogPssKb` | {'int': 4069} |
| `boxNodeOtherPssKb` | {'int': 4069} |
| `cookiePersistPssKb` | {'int': 4069} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4069} |
| `execDaemonWindowProcesses` | {'int': 4069} |
| `execDaemonWindowPssKb` | {'int': 4069} |
| `kind` | {'str': 4069} |
| `playwrightServerPssKb` | {'int': 4069} |
| `playwrightWorkerPssKb` | {'int': 4069} |
| `sandHostPssKb` | {'int': 4069} |
| `sessionSyncPssKb` | {'int': 4069} |
| `supervisorPssKb` | {'int': 4069} |
| `uaGovernorPssKb` | {'int': 4069} |
| `unrecognizedNodeProcesses` | {'int': 4069} |
| `unrecognizedNodePssKb` | {'int': 4069} |
| `webBotAuthPssKb` | {'int': 4069} |
| `windowRouterPssKb` | {'int': 4069} |
| `xfcePanelPssKb` | {'int': 4069} |
| `xvfbPssKb` | {'int': 4069} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 936} |
| `kind` | {'str': 936} |
| `source` | {'str': 936} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4069 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
